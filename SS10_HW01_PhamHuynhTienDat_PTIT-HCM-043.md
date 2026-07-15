# BÀI TẬP VỀ NHÀ SESSION 10
## BÀI 1: PHÂN TÍCH & LẠC CHỌN CHIẾN LƯỢC TÀI LIỆU HÓA

### THÔNG TIN HỌC VIÊN
- **Họ và tên:** Phạm Huỳnh Tiến Đạt
- **Mã học viên:** PTIT-HCM-043
- **Lớp:** AI Application in Action

---

## I. ĐÁP ÁN PHƯƠNG ÁN ĐƯỢC CHỌN

> [!IMPORTANT]
> **Phương án tối ưu nhất là Phương án B:**
> Khởi tạo workspace trong **Antigravity (version 1.23+)**, index toàn bộ thư mục `Guai-api`. Sử dụng prompt: *"Act as a System Analyst. Đọc toàn bộ luồng xử lý từ API endpoint `/api/v1/checkout`, đi qua các service và filter bảo mật. Hãy tổng hợp logic nghiệp vụ thành một bản đặc tả Use Case (SRS format) bao gồm: Pre-conditions, Main flow, và Exceptions."*

---

## II. PHÂN TÍCH CHI TIẾT LÝ DO LỰA CHỌN PHƯƠNG ÁN B (ANTIGRAVITY)

Phương án B phát huy tối đa sức mạnh của **Agentic AI** và các tính năng nâng cao được giới thiệu trong Session 10 nhờ các yếu tố sau:

*   **Khả năng hiểu toàn bộ Workspace (Repository-level Context):**
    *   Antigravity không chỉ đọc từng file riêng lẻ mà thực hiện **indexing toàn bộ dự án** (`Guai-api`). Điều này tạo ra một đồ thị ngữ cảnh (Context Graph) liên kết giữa các thành phần khác nhau như Controller, Service, Repository, JWT Security Filter, DTOs, Exception Handler và các file cấu hình.
    *   AI có thể tự động truy vết luồng đi của dữ liệu (data flow) từ lúc request đi vào Security Filter, kiểm tra JWT, chuyển đến Controller, gọi Service xử lý nghiệp vụ, tương tác với Database qua Repository và trả về Response.
*   **Khả năng tự động dò quét luồng (Flow Traversal & Traceability):**
    *   Chỉ cần điểm bắt đầu là API endpoint `/api/v1/checkout`, Antigravity có thể sử dụng các công cụ tìm kiếm ngữ nghĩa (Semantic Search) hoặc tìm kiếm định vị ký hiệu (Definition/Reference tracking) để tự động "đi qua" các Service và Filter bảo mật liên quan mà không cần con người chỉ định cụ thể từng file.
    *   Điều này giúp phát hiện ra các logic ngầm định (implicit logic) như: cách JWT Filter chặn các token hết hạn (Exception), cách Service gọi bên thứ ba để thanh toán, hoặc cách Repository xử lý transaction rollback khi gặp lỗi.
*   **Tận dụng tốt cơ chế Prompt Engineering & Role Play:**
    *   Prompt *"Act as a System Analyst"* định hình phong cách, thuật ngữ và cấu trúc đầu ra chuẩn hóa của một kỹ sư phân tích nghiệp vụ.
    *   Yêu cầu đầu ra theo định dạng SRS cụ thể (*Pre-conditions, Main flow, Exceptions*) giúp AI tập trung trích xuất đúng các thông tin nghiệp vụ cần thiết, loại bỏ các chi tiết kỹ thuật dư thừa (như cú pháp Java, khai báo biến, import thư viện) để tạo ra tài liệu có giá trị sử dụng cao.
*   **Tiết kiệm thời gian và giảm thiểu sai sót do con người:**
    *   Lập trình viên không cần đóng vai trò "cầu nối ngữ cảnh" (context bridge) bằng cách copy-paste thủ công. Toàn bộ quá trình tổng hợp được thực hiện tự động và nhất quán bởi AI Agent.

---

## III. PHÂN TÍCH LỖ HỔNG VÀ RỦI RO CỦA PHƯƠNG ÁN A (VSCODE + COPILOT CHAT)

Phương án A bộc lộ nhiều hạn chế lớn khi đối mặt với một luồng logic phân tán qua nhiều thành phần:

*   **Rủi ro nghiêm trọng về thất thoát ngữ cảnh (Severe Context Loss & Fragmentation):**
    *   Khi bôi đen từng đoạn code trong từng file và yêu cầu giải thích, Copilot Chat chỉ hoạt động trên phạm vi ngữ cảnh cục bộ (Local Context) của đoạn code đó.
    *   AI hoàn toàn "mù" đối với các thành phần nằm ở file khác. Ví dụ: Khi giải thích logic trong `CheckoutController`, AI không biết `CheckoutService` thực sự làm gì phía sau (vì chỉ thấy lời gọi hàm), và cũng không biết `JwtSecurityFilter` đã validate những điều kiện gì trước đó.
*   **Thiếu khả năng kết nối và tổng hợp luồng nghiệp vụ (Lack of System-level Integration):**
    *   Copilot Chat giải thích code dưới góc độ lập trình viên (technical explanation - ví dụ: "đoạn code này khởi tạo đối tượng, kiểm tra null...").
    *   Con người phải tự mình đọc hiểu các mảnh ghép rời rạc này rồi dùng tư duy của mình để chắp vá lại thành một luồng nghiệp vụ hoàn chỉnh. Điều này dễ dẫn đến việc hiểu sai thứ tự thực thi hoặc bỏ sót các bước trung gian quan trọng.
*   **Hiệu suất làm việc thấp (Low Efficiency):**
    *   Người dùng phải lặp đi lặp lại thao tác: Mở file -> Bôi đen -> Chat -> Đọc -> Lưu lại -> Mở file tiếp theo. Quá trình này tốn nhiều thời gian và công sức thủ công.

---

## IV. PHÂN TÍCH LỖ HỔNG VÀ RỦI RO CỦA PHƯƠNG ÁN C (WEB UI CHATGPT/GEMINI)

Mặc dù có vẻ nhanh hơn Phương án A vì gộp chung các file, Phương án C vẫn chứa đựng các rủi ro lớn:

*   **Giới hạn về nhận diện phụ thuộc ẩn (Missing Implicit Dependencies):**
    *   Người dùng tự tay chọn và copy 5 file Java. Tuy nhiên, logic thanh toán thực tế có thể liên quan đến các file khác mà người dùng không nhận ra hoặc bỏ quên, ví dụ:
        *   `PaymentStatus` (Enum định nghĩa trạng thái giao dịch).
        *   `GlobalExceptionHandler` (Nơi bắt các lỗi thanh toán để trả về mã lỗi cụ thể).
        *   `PaymentConfig` (Các cấu hình bảo mật hoặc tích hợp cổng thanh toán).
    *   Khi thiếu các file này, AI trên Web UI sẽ không có đủ dữ liệu để mô tả đầy đủ phần *Exceptions* hoặc *Pre-conditions*, dẫn đến tài liệu SRS bị thiếu sót nghiêm trọng.
*   **Không gian ngữ cảnh bị nhiễu (Context Noise & Token Waste):**
    *   Việc copy-paste nguyên văn toàn bộ file code (bao gồm cả import, getter/setter, các hàm bổ trợ không liên quan) khiến cửa sổ ngữ cảnh của AI bị lấp đầy bởi các thông tin nhiễu.
    *   Mặc dù các mô hình lớn hiện nay có context window rất rộng, việc đưa quá nhiều code thô không qua lọc (filter) vẫn làm giảm độ chính xác của câu trả lời (Lost in the Middle phenomenon).
*   **Không thể tự động cập nhật khi mã nguồn thay đổi (Out of Sync):**
    *   Mỗi khi logic thanh toán trong code được cập nhật, tài liệu SRS sẽ ngay lập tức bị lỗi thời. Với Phương án C, người dùng phải thực hiện lại quy trình copy-paste thủ công từ đầu. Trong khi với Antigravity, ta chỉ cần chạy lại câu prompt trên workspace đã được cập nhật tự động.

---

## V. BẢNG SO SÁNH TỔNG QUAN GIỮA CÁC PHƯƠNG ÁN

| Tiêu chí so sánh | Phương án A (VSCode + Copilot) | Phương án B (Antigravity) | Phương án C (Web UI ChatGPT/Gemini) |
| :--- | :--- | :--- | :--- |
| **Phạm vi ngữ cảnh** | Cục bộ (Single-file/Selected block) | **Toàn bộ Workspace (Global/Repo-level)** | Giới hạn trong các file được copy |
| **Mức độ tự động hóa** | Thấp (Thực hiện thủ công nhiều lần) | **Cao (Tự động truy vết và tổng hợp)** | Trung bình (Copy-paste thủ công) |
| **Khả năng nhận diện dependency ẩn** | Không thể | **Tốt (Nhờ cơ chế indexing dự án)** | Kém (Phụ thuộc hoàn toàn vào mắt người chọn) |
| **Chất lượng đặc tả SRS** | Kém (Rời rạc, thiên về giải thích kỹ thuật) | **Xuất sắc (Đúng định dạng Use Case nhờ Role Play)** | Khá (Dễ thiếu sót Exceptions hoặc thông tin cấu hình) |
| **Tính cập nhật (Sync)** | Phức tạp, phải làm lại từ đầu | **Dễ dàng (Chỉ cần chạy lại prompt trên workspace mới)** | Phức tạp, dễ sai sót phiên bản |

---

### KẾT LUẬN
**Phương án B (Sử dụng Antigravity)** là chiến lược tối ưu nhất để thực hiện yêu cầu tài liệu hóa nghiệp vụ từ mã nguồn lớn. Nó giải quyết triệt để bài toán **Context Loss** (thất thoát ngữ cảnh) bằng cách đứng ở góc nhìn toàn hệ thống, tự động hóa việc kết nối luồng dữ liệu giữa các tầng kiến trúc (Controller - Service - Repository - Filter), đồng thời tối ưu hóa công sức của kỹ sư hệ thống.
