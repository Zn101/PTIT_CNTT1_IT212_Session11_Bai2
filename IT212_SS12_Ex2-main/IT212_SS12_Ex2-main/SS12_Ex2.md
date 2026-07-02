# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
## Dự án: eKYC Onboarding API Service (ABC Bank)
**Đối tượng:** Backend API Project
**Trạng thái:** Draft
**Phiên bản:** 1.0

---

## 1. Tổng quan hệ thống API & Các thành phần cần tạo (API Components)

Hệ thống API hoạt động như một lớp trung gian (Back-end API Gateway & Services) điều phối toàn bộ dữ liệu từ Mobile App, tích hợp các đối tác eKYC, hệ thống quản trị rủi ro và giao tiếp với hệ thống Core Banking.

Các thành phần hệ thống cần xây dựng trong dự án API:

```
[Mobile App] ---> [ API Gateway / Route Manager ]
                       |
                       +---> [ Auth & OTP Service ] (Xác thực SĐT/Email, sinh OTP, lưu Session JWT)
                       |
                       +---> [ Document & OCR Integration Service ] (Gọi eKYC Gateway, lưu trữ ảnh tạm)
                       |
                       +---> [ Biometrics & Liveness Service ] (Gọi Face Match API, đối chiếu C06)
                       |
                       +---> [ Fraud & AML Client Service ] (Quét danh sách cấm, chấm điểm Risk Score)
                       |
                       +---> [ Core Banking Adapter ] (Đăng ký CIF, mở Tài khoản qua REST/SOAP)
                       |
                       +---> [ Back-office Integration Service ] (Cung cấp API cho Portal hậu kiểm)
```

1. **Auth & OTP Service**: Quản lý đăng ký số điện thoại, tạo OTP (mã hóa trong Redis), xác thực OTP và cấp JWT token tạm thời cho phiên đăng ký (Registration Session Token).
2. **eKYC Integration Service**: SDK/Adapter kết nối với bên thứ ba hoặc Core AI để phân tích ảnh CCCD (OCR) và xử lý sinh trắc học (Liveness, Face Matching).
3. **Storage Client**: Xử lý việc upload ảnh CCCD và video selfie lên kho lưu trữ bảo mật (S3 hoặc MinIO) và quản lý phân quyền truy cập ảnh.
4. **Fraud & Compliance Gateway**: Tích hợp với hệ thống dữ liệu AML, danh sách đen của ngân hàng và chấm điểm rủi ro hành vi của thiết bị.
5. **Core Banking Connector (ESB/API Adapter)**: Module giao tiếp bảo mật với Core Banking (tạo CIF và Tài khoản thanh toán).
6. **Audit & Log Service**: Lưu trữ toàn bộ dấu vết hệ thống (Audit Trail) phục vụ công tác thanh tra và chống gian lận nội bộ.

---

## 2. Lược đồ mô hình quan hệ đối tượng (ORD - Object Relationship Diagram)

Lược đồ mô hình dữ liệu (Entity-Relationship/Object Relationship Diagram) dưới đây thiết kế các thực thể cốt lõi lưu trữ trạng thái đăng ký eKYC của khách hàng.

```mermaid
classDiagram
    class CustomerOnboarding {
        +UUID onboarding_id [PK]
        +String phone_number [Unique]
        +String email
        +String session_token
        +String status (INITIATED, OTP_VERIFIED, DOC_SUBMITTED, BIOMETRIC_PASSED, COMPLETED, GREY_ZONE, REJECTED)
        +DateTime created_at
        +DateTime updated_at
        +UUID assigned_reviewer_id [FK]
    }

    class DocumentInfo {
        +UUID document_id [PK]
        +UUID onboarding_id [FK]
        +String doc_type (CCCD_CHIP)
        +String doc_number [Unique]
        +String full_name
        +Date date_of_birth
        +String gender
        +String place_of_origin
        +String place_of_residence
        +String ocr_raw_data (JSON)
        +String front_image_url
        +String back_image_url
        +Boolean is_valid_doc
        +DateTime uploaded_at
    }

    class BiometricVerification {
        +UUID verification_id [PK]
        +UUID onboarding_id [FK]
        +Float liveness_score
        +Float face_match_score
        +String selfie_video_url
        +String selfie_photo_url
        +String biometric_status (PASS, FAIL, SUSPICIOUS)
        +DateTime verified_at
    }

    class OTPTransaction {
        +UUID otp_id [PK]
        +String phone_number
        +String otp_code
        +String otp_type (SMS, VOICE, EMAIL)
        +Integer retry_count
        +Boolean is_verified
        +DateTime expired_at
        +DateTime created_at
    }

    class FraudRiskCheck {
        +UUID check_id [PK]
        +UUID onboarding_id [FK]
        +Float risk_score
        +Boolean aml_blacklist_match
        +Boolean pep_match
        +String risk_indicators (JSON)
        +String final_decision (PASS, REVIEW, REJECT)
        +DateTime checked_at
    }

    class OnboardingAuditLog {
        +UUID log_id [PK]
        +UUID onboarding_id [FK]
        +String actor_id (SYSTEM / USER_ID)
        +String action
        +String description
        +String ip_address
        +DateTime created_at
    }

    CustomerOnboarding "1" --> "0..1" DocumentInfo : "chứa thông tin giấy tờ"
    CustomerOnboarding "1" --> "0..1" BiometricVerification : "có dữ liệu sinh trắc học"
    CustomerOnboarding "1" --> "0..*" OnboardingAuditLog : "lưu vết hoạt động"
    CustomerOnboarding "1" --> "0..1" FraudRiskCheck : "được kiểm tra rủi ro"
    OTPTransaction "0..*" --> "1" CustomerOnboarding : "liên kết xác thực qua SĐT"
```

---

## 3. Biểu đồ Use Case tổng quan (Use Case Diagram)

Dưới đây là sơ đồ ca sử dụng hệ thống từ góc nhìn tương tác API giữa Khách hàng (qua Mobile App), Hệ thống ngoài và Nhân viên Back-office.

```mermaid
usecaseDiagram
    actor "Khách hàng" as customer
    actor "Kiểm soát viên BO" as bo
    actor "eKYC Partner API (C06/OCR)" as ekyc_api
    actor "Core Banking" as core

    rectangle "eKYC Onboarding API System" {
        usecase "UC-API-01: Đăng ký & Xác thực OTP" as uc_otp
        usecase "UC-API-02: Xác thực Giấy tờ & OCR" as uc_ocr
        usecase "UC-API-03: Xác thực Sinh trắc học Liveness" as uc_bio
        usecase "UC-API-04: Tạo CIF & Mở Tài khoản STP" as uc_stp
        usecase "UC-API-05: Thẩm định Hậu kiểm Vùng xám" as uc_review
    }

    customer --> uc_otp
    customer --> uc_ocr
    customer --> uc_bio
    
    uc_ocr --> ekyc_api : "Tích hợp OCR"
    uc_bio --> ekyc_api : "So khớp & Liveness"
    uc_stp --> core : "Đăng ký CIF"
    
    bo --> uc_review
```

---

## 4. Mô tả chi tiết các Use Case (Trình bày dạng bảng)

### 4.1. UC-API-01: Đăng ký & Xác thực OTP

| Thuộc tính | Mô tả chi tiết |
| :--- | :--- |
| **Mã Use Case** | **UC-API-01** |
| **Tên Use Case** | Đăng ký thông tin liên hệ và Xác thực OTP |
| **Mô tả** | API tiếp nhận thông tin khởi tạo tài khoản, sinh OTP gửi về thiết bị khách hàng và xác thực OTP để mở phiên đăng ký (Session). |
| **Tác nhân tham gia**| Khách hàng (chủ thể chính), Hệ thống OTP (SMS Gateway). |
| **Tiền điều kiện** | Khách hàng đã cài đặt App và có số điện thoại hoạt động tại Việt Nam. |
| **Luồng sự kiện chính (Basic Flow)** | 1. Ứng dụng gửi yêu cầu khởi tạo (`POST /api/v1/auth/register`) kèm số điện thoại.<br>2. API kiểm tra định dạng SĐT và trạng thái tài khoản trên Core Banking.<br>3. API sinh mã OTP ngẫu nhiên (6 chữ số), lưu giá trị vào Redis kèm TTL là 120s và tăng bộ đếm giao dịch.<br>4. API gọi đối tác SMS Gateway để gửi tin nhắn OTP cho khách hàng, đồng thời trả về mã `onboarding_id` tạm thời.<br>5. Khách hàng nhập OTP và gửi yêu cầu (`POST /api/v1/auth/verify-otp`) kèm `onboarding_id` và mã OTP.<br>6. API kiểm tra mã OTP trong Redis:<br>&nbsp;&nbsp;&nbsp;&nbsp;- So khớp mã chính xác và chưa hết hạn.<br>&nbsp;&nbsp;&nbsp;&nbsp;- Cập nhật trạng thái `CustomerOnboarding` thành `OTP_VERIFIED`.<br>7. API sinh mã `session_token` (JWT) có hiệu lực trong 30 phút, lưu và trả về cho Mobile App làm khóa xác thực cho các API tiếp theo. |
| **Luồng ngoại lệ (Exceptions)** | **3a. Số điện thoại đã đăng ký CIF hợp lệ:** Hệ thống trả về mã lỗi `409 Conflict` (SĐT đã tồn tại tài khoản), hướng dẫn đăng nhập trực tiếp.<br>**6a. OTP nhập sai:** Trả về lỗi `400 Bad Request`, giảm số lần thử còn lại. Nếu thử sai quá 3 lần, khóa SĐT trong 15 phút.<br>**6b. OTP hết hiệu lực:** Trả về mã lỗi `410 Gone` (OTP expired), yêu cầu khách hàng gửi lại OTP mới. |
| **Hậu điều kiện** | Khách hàng được cấp JWT Token tạm thời để truy cập vào các bước OCR và quét sinh trắc học tiếp theo. |

---

### 4.2. UC-API-02: Xác thực Giấy tờ & OCR

| Thuộc tính | Mô tả chi tiết |
| :--- | :--- |
| **Mã Use Case** | **UC-API-02** |
| **Tên Use Case** | Upload giấy tờ CCCD, kiểm tra thật/giả và trích xuất OCR |
| **Mô tả** | API tiếp nhận ảnh chụp 2 mặt CCCD, lưu trữ bảo mật, gọi cổng eKYC Engine để phân tích thực giả và trích xuất dữ liệu chữ phục vụ hiển thị. |
| **Tác nhân tham gia**| Khách hàng (qua App), eKYC Engine Partner. |
| **Tiền điều kiện** | Khách hàng đã được xác thực OTP thành công và có `session_token` hợp lệ trong Header (Bearer Token). |
| **Luồng sự kiện chính (Basic Flow)** | 1. Mobile App tải lên ảnh chụp 2 mặt CCCD gắn chip (`POST /api/v1/ekyc/upload-document`).<br>2. API thực hiện phân quyền và lưu trữ ảnh gốc vào Object Storage bảo mật (Mã hóa đầu cuối).<br>3. API gọi cổng API của eKYC Engine để kiểm định chất lượng ảnh (độ sáng, mờ) và nhận dạng giả mạo giấy tờ (Anti-spoofing).<br>4. eKYC Engine trả về kết quả hợp lệ cùng dữ liệu văn bản đã trích xuất từ thẻ chip.<br>5. API lưu dữ liệu trích xuất vào bảng `DocumentInfo` liên kết với hồ sơ khách hàng, cập nhật trạng thái hồ sơ thành `DOC_SUBMITTED`.<br>6. API trả về mã thành công kèm dữ liệu OCR dạng JSON cho Mobile App hiển thị cho người dùng xác thực.<br>7. Khách hàng xác nhận thông tin (hoặc sửa đổi những trường được phép) qua API `POST /api/v1/ekyc/confirm-data`. API cập nhật bản ghi trong DB. |
| **Luồng ngoại lệ (Exceptions)** | **3a. Giấy tờ không hợp lệ (Phát hiện giả mạo, chụp màn hình, mất góc, quá mờ):** API trả về lỗi `422 Unprocessable Entity` kèm thông báo lỗi cụ thể (ví dụ: "Ảnh mặt sau bị mất góc, vui lòng chụp lại"). Trạng thái hồ sơ được giữ nguyên.<br>**7a. Khách hàng chỉnh sửa thông tin cốt lõi (Số CCCD, Họ tên, Ngày sinh) sai lệch quá mức so với dữ liệu gốc OCR:** API ghi nhận cờ rủi ro `ocr_tampered = true` để phục vụ quy trình đánh giá điểm tin cậy rủi ro tại UC-API-04. |
| **Hậu điều kiện** | Thông tin giấy tờ định danh và hình ảnh CCCD được lưu trữ an toàn trong DB & Cloud Storage. |

---

### 4.3. UC-API-03: Xác thực Sinh trắc học Liveness & Face Matching

| Thuộc tính | Mô tả chi tiết |
| :--- | :--- |
| **Mã Use Case** | **UC-API-03** |
| **Tên Use Case** | Thực hiện Liveness Check khuôn mặt và So khớp sinh trắc học |
| **Mô tả** | API tiếp nhận video quét khuôn mặt và ảnh selfie của khách hàng, gọi công nghệ sinh trắc học đối sánh với ảnh CCCD và CSDL Quốc gia. |
| **Tác nhân tham gia**| Khách hàng (qua App), eKYC Engine, CSDL Quốc gia (C06). |
| **Tiền điều kiện** | Khách hàng đã hoàn thành bước gửi thông tin giấy tờ (`status = DOC_SUBMITTED`). |
| **Luồng sự kiện chính (Basic Flow)** | 1. Mobile App gửi video Liveness và ảnh chân dung chụp trực tiếp (`POST /api/v1/ekyc/verify-biometric`).<br>2. API lưu video và ảnh selfie vào Storage bảo mật.<br>3. API gọi dịch vụ eKYC Liveness Engine để phân tích thực thể sống (chống giả mạo bằng video phát lại, mặt nạ silicon...).<br>4. API gọi dịch vụ Face Match Engine đối sánh ảnh chân dung live với ảnh chân dung trích xuất từ thẻ CCCD.<br>5. API thực hiện kết nối đồng thời qua cổng API C06 Bộ Công an để đối sánh tính hợp lệ sinh trắc học của CCCD chip.<br>6. eKYC Engine trả về kết quả đạt độ tin cậy ($92\%$ - ngưỡng an toàn $\ge 85\%$).<br>7. API lưu thông số sinh trắc học vào bảng `BiometricVerification`, cập nhật trạng thái hồ sơ của khách hàng thành `BIOMETRIC_PASSED`. |
| **Luồng ngoại lệ (Exceptions)** | **3a. Liveness Check thất bại (Phát hiện giả mạo khuôn mặt):** Hệ thống ghi nhận trạng thái từ chối, trả về lỗi `400 Bad Request` kèm mã lỗi giả mạo. Từ chối mở tài khoản trực tiếp.<br>**6a. Điểm so sánh khuôn mặt (Face Match) thấp dưới 70%:** Hệ thống tự động từ chối hồ sơ (Red Zone), trả về mã từ chối.<br>**6b. Điểm so sánh nằm trong khoảng Grey Zone (70% - 85%):** Hệ thống cập nhật trạng thái hồ sơ thành `GREY_ZONE`, chuyển tiếp hồ sơ sang hàng đợi duyệt thủ công (UC-API-05). Trả về thông báo thành công một phần, hẹn phản hồi sau tối đa 30 phút. |
| **Hậu điều kiện** | Dữ liệu sinh trắc học được lưu vết và trạng thái hồ sơ chuyển sang đã xác minh sinh trắc học thành công (hoặc chờ phê duyệt thủ công). |

---

### 4.4. UC-API-04: Tạo CIF & Mở Tài khoản Tự động (STP)

| Thuộc tính | Mô tả chi tiết |
| :--- | :--- |
| **Mã Use Case** | **UC-API-04** |
| **Tên Use Case** | Đánh giá rủi ro AML, Khởi tạo CIF và Tài khoản thanh toán tự động (Straight-Through Processing) |
| **Mô tả** | API thực hiện kiểm tra rủi ro lần cuối qua hệ thống AML/Blacklist, gọi các API Core Banking để cấp mã khách hàng và số tài khoản thanh toán tự động. |
| **Tác nhân tham gia**| Hệ thống tự động (Core Banking API, Fraud & AML System). |
| **Tiền điều kiện** | Hồ sơ khách hàng đạt trạng thái `BIOMETRIC_PASSED` (đã qua eKYC tự động thành công). |
| **Luồng sự kiện chính (Basic Flow)** | 1. Hệ thống tự động kích hoạt luồng hoàn tất sau khi bước sinh trắc học hoàn tất thành công (`POST /api/v1/onboarding/complete`).<br>2. API gọi dịch vụ `FraudRiskCheck` quét thông tin định danh cá nhân của khách hàng trên CSDL Chống rửa tiền (AML), danh sách cấm vận toàn cầu (OFAC) và danh sách PEP.<br>3. Hệ thống trả về kết quả: Không phát hiện (Pass).<br>4. API gọi Service Core Banking kết nối bảo mật qua ESB thực hiện tạo mã thông tin khách hàng (CIF).<br>5. Core Banking trả về mã CIF thành công.<br>6. API tiếp tục gửi lệnh tạo Số tài khoản thanh toán mặc định gắn liền với mã CIF vừa tạo.<br>7. Core Banking trả về Số tài khoản.<br>8. API cập nhật trạng thái hồ sơ thành `COMPLETED`, lưu số tài khoản mới phát hành vào cơ sở dữ liệu.<br>9. API kích hoạt SMS/Email Gateway gửi thông báo chào mừng và thông tin đăng nhập Internet Banking cho khách hàng.<br>10. Trả về phản hồi thành công hoàn toàn cho thiết bị người dùng. |
| **Luồng ngoại lệ (Exceptions)** | **2a. Trùng khớp danh sách đen (Blacklist/AML Match):** API lập tức chuyển trạng thái hồ sơ sang `REJECTED`, ghi log chi tiết cảnh báo rủi ro AML gửi cho phòng giám sát tuân thủ, trả về thông tin từ chối mở tài khoản cho App khách hàng.<br>**4a. Kết nối Core Banking gặp sự cố gián đoạn:** Hệ thống kích hoạt cơ chế thử lại (Retry Pattern) tối đa 3 lần. Nếu vẫn lỗi, chuyển hồ sơ sang trạng thái `PENDING_RETRY` trên hàng đợi hệ thống để xử lý bù tự động (Reconciliation batch) mà không từ chối hồ sơ của khách hàng. |
| **Hậu điều kiện** | Tài khoản thanh toán đã hoạt động trực tuyến trên hệ thống Core Banking, thông tin liên lạc và đăng ký của khách hàng được hoàn tất. |

---

## 5. Danh sách đặc tả Endpoint API Core (Core API Spec)

Toàn bộ API yêu cầu trả về dữ liệu định dạng **JSON**, sử dụng các mã HTTP Status Code chuẩn (`200 OK`, `201 Created`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `409 Conflict`, `422 Unprocessable Entity`, `500 Internal Server Error`).

| Phương thức | Đường dẫn API | Xác thực | Mô tả chức năng |
| :--- | :--- | :--- | :--- |
| **POST** | `/api/v1/auth/register` | Không | Khởi tạo phiên đăng ký, nhận SĐT & Email và gửi OTP. |
| **POST** | `/api/v1/auth/verify-otp` | Không | Xác thực mã OTP và cấp `session_token` (JWT) tạm thời. |
| **POST** | `/api/v1/ekyc/upload-document`| JWT | Tải lên 2 mặt CCCD, lưu trữ và thực hiện OCR + Check thật giả. |
| **POST** | `/api/v1/ekyc/confirm-data` | JWT | Người dùng gửi xác nhận/điều chỉnh các trường thông tin OCR. |
| **POST** | `/api/v1/ekyc/verify-biometric` | JWT | Gửi video Liveness và ảnh chân dung để đối khớp sinh trắc học. |
| **POST** | `/api/v1/onboarding/complete` | JWT | Gọi hệ thống quét AML/Risk và kích hoạt mở CIF/Tài khoản Core. |
| **GET** | `/api/v1/backoffice/reviews` | JWT (BO) | Lấy danh sách hồ sơ rơi vào vùng Grey Zone chờ duyệt hậu kiểm. |
| **POST** | `/api/v1/backoffice/reviews/{id}`| JWT (BO) | Kiểm soát viên gửi quyết định Phê duyệt (Approve) hoặc Từ chối (Reject). |
