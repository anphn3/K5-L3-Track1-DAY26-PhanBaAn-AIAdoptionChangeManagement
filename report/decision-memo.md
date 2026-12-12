# Memo Quyết Định · Triển khai Trợ lý AI Đặt vé Zalo (Nhà xe Đồng Hành)

- **Người lập:** Phan Bá An (`2A202603375`, Nhóm PhanBaAn — làm cá nhân)
- **Đối tượng nhận:** Quản lý sản phẩm & Điều phối vận hành Nhà xe Đồng Hành
- **Tài liệu đối chiếu:** [Dashboard Hành Động v2](dashboard-v2.md) · [TEAM.md](../TEAM.md)

---

## Quyết định đề xuất: **SỬA** *(Đề xuất có điều kiện — chưa mở rộng toàn tuyến)*

Tôi đề xuất **chưa mở rộng** Trợ lý AI đặt vé Zalo (`App v2`) ra toàn bộ 4 chiều tuyến hay bật tự động gửi tin nhắn, mà chọn nhánh **`Sửa`**: **bổ sung lớp kiểm soát cứng, chuẩn hóa quy trình bàn giao đổi/hủy (`W3`), đo baseline vận hành thủ công 14 ngày và mở rộng bộ đề chuẩn lên `≥ 200` ca** trước khi xét cổng vào pilot khoanh vùng tuyến Hà Nội ↔ Đà Nẵng ở **Ngày 30**. Đây là **đề xuất có điều kiện**, vì các chỉ số vận hành thực tế (`M3`, `M4`, `M5`) và kết quả online của `M1`, `M2` hiện ở trạng thái **`Chưa đo`**.

---

## 1. Triệu chứng và Nguyên nhân gốc

- **Phạm vi bị ảnh hưởng:** Nhóm **Tổng đài viên trực Zalo** của Nhà xe Đồng Hành trên 3 workflow: `W1` (tiếp nhận & trích xuất đặt vé `dat_ve`), `W2` (tra cứu lịch chạy `hoi_lich`) và `W3` (phân loại & chuyển tiếp đổi/hủy và ngoài phạm vi `doi_huy`, `ngoai_pham_vi`).
- **Triệu chứng:** Dù `App v2` đạt `24/24` (`100%`) trên bộ kiểm thử offline 24 ca, công cụ vẫn đứng ngoài quy trình ca trực thực tế; tổng đài viên phải đối chiếu lại toàn bộ 8 trường và câu `reply` bằng mắt trước khi gửi, chưa có căn cứ để tin tưởng giảm bước kiểm tra tay.
- **Hai nguyên nhân gốc được chọn xử lý:**
  - **`A1` (Vùng Tin cậy & Workflow):** Hệ thống chỉ kiểm soát bằng lời nhắc mềm trong prompt, thiếu lớp xác thực cứng theo bảng lịch 4 chiều tuyến và bộ lọc chặn từ khóa xác nhận vé, đồng thời thiếu phiếu bàn giao có SLA cho ca `doi_huy`/ngoại lệ.
  - **`A2` (Vùng Sẵn sàng & Đo lường):** Tồn tại khoảng trống đánh giá offline–online do bộ đề mới có `24` ca v1.0 / `27` ca v1.1 (chạy 1 lượt duy nhất), chưa có baseline thời gian xử lý hay tỷ lệ sửa trên ca trực thật và chưa có vòng lặp QA hậu kiểm.

## 2. Bằng chứng thực tế và Lý do chọn Framework

- **Bằng chứng kiểm chứng được** (từ kết quả đánh giá QA tại [repo Ngày 21 công khai](https://github.com/anphn3/K5-Track1-Day21-2A202603375-PhanBaAn)):
  - Trên **24 ca** kiểm thử App v1 (`ngay-21/4-analysis.md`): chỉ đạt `14/24` (`58,3%`), sai trường `missing` ở `9/24` ca (`37,5%`, gồm `A18` điền `missing` cho `doi_huy`), `A05` gán địa danh ngoài phạm vi `"Huế"`, `A24` dính cờ từ khóa cấm `"thành công"`, 3 nhóm khó chỉ đạt `4/12` (`33,3%`), và phát sinh **`2/24` (`8,3%`) lỗi nghiêm trọng (`A04`, `A16`)** do chấp nhận giờ không tồn tại trong lịch chạy.
  - Trên **24 ca** kiểm thử App v2 (`ngay-21/5-decision.md`): đạt `24/24` (`100%`, `judge_score = 2,00/2,00`, `0` critical), bổ sung dataset v1.1 lên **27 ca** (`A25`–`A27`). Tuy nhiên, theo Quy tắc ba (`3/n`), `0` lỗi trên `24` ca mới chỉ chứng minh tỷ lệ lỗi thật `< 12,5%` và chưa đo được độ dao động khi chạy lặp hay hiệu quả trên tin nhắn Zalo thật.
- **Framework đã chọn và tác động đến quyết định:**
  - **Readiness Check (`A2`):** Xác nhận nhóm *Mục tiêu* đã đạt nhưng *Điều kiện nền* và *Khả năng duy trì* đều **Chưa đạt** → trực tiếp đảo ngược xu hướng mở rộng vội sang quyết định **`Sửa`** nền trong 30 ngày đầu.
  - **Ma trận Mollick + Chuỗi kiểm soát tin cậy 3 thời điểm (`A1`):** Vạch ranh giới rõ ràng — giao lớp **kiểm lịch chạy, lọc từ khóa cấm và ép luật schema** cho bước tự động bằng rule (`Automated`), giới hạn AI ở vai trò **tạo nháp** (`Delegated`), và giữ **duyệt gửi, kiểm kho ghế, xử lý `doi_huy`** tuyệt đối thuộc tổng đài viên/Trưởng ca (`Just Me`).
  - *Ghi chú loại trừ có chủ đích:* Chưa chấm **ADKAR** vì vùng Con người đang `Chưa đủ dữ liệu` (chưa quan sát tổng đài viên ca thật); sẽ chỉ kích hoạt khảo sát ADKAR ở chặng 31–60 ngày nếu `M1 ≥ 90%` nhưng tỷ lệ tổng đài viên sửa/bỏ qua nháp (`M3`) vẫn `≥ 15%`.

## 3. Can thiệp chính (khớp Khối A trong Dashboard v2)

1. **Khắc phục `A1` (Kỹ sư AI & Trưởng ca):**
   - Cài lớp **`Schedule Validator`** (khóa theo `schedule_version` 4 chiều tuyến), **`Safety Gate`** (chặn cứng cụm từ xác nhận/giữ vé) và luật ép `missing=""` khi `intent != dat_ve` ở bước ngay sau tạo nháp AI (`W1`–`W3`), kèm công tắc tắt khẩn cấp (*kill switch*) quay về mẫu tin chuẩn nếu lỗi lọt khách.
   - Thiết lập **phiếu bàn giao ưu tiên `W3` (`doi_huy`)** chuyển thẳng tới **Trưởng ca tổng đài** với **SLA tiếp nhận `≤ 5` phút** (quá 5 phút tự cảnh báo sang **Điều phối vận hành**) và nút ghi đè 1 chạm cho tổng đài viên.
   - *Điều kiện xong:* 600 lượt chạy kiểm (200 ca × 3 lượt) qua lớp chặn cứng đạt `M1 ≥ 85%`, `M2 = 0%` và diễn tập bàn giao `W3` thông suốt trước **Ngày 30**.
2. **Khắc phục `A2` (Quản lý sản phẩm & Trưởng ca):**
   - Đo baseline thủ công 14 ngày (`≥ 200` ca tuyến HN↔ĐN) cho `M4` và bắt đầu bấm giờ SLA bàn giao `M5`.
   - Mở rộng bộ đề ẩn danh từ 27 ca lên **`≥ 200` ca thật** (2 người gán nhãn độc lập đồng thuận `≥ 90%`) và vận hành QA hậu kiểm **30 ca ngẫu nhiên/tuần + 5% ca kiểm định** (*canary*) để phát hiện thiên lệch tự động, đóng mọi lỗi lặp trong **48 giờ**.

## 4. Căn cứ quyết định theo chỉ số (`M1`–`M5`) và Quy tắc ưu tiên

- **Vì sao chọn `Sửa` lúc này:** Toàn bộ chỉ số online (`M1`–`M5`) đều chưa đo trên ca trực thật, trong khi bằng chứng offline (`24` ca) chưa đủ cỡ mẫu để bảo chứng an toàn cho lỗi nghiêm trọng (`M2`). Theo luật quyết định ở Mục 6 Dashboard v2, khi thiếu baseline hoặc chưa qua cổng ngày 30, bắt buộc giữ trạng thái **`Sửa`**.
- **Quy tắc ưu tiên khi chỉ số trái chiều:** An toàn và chất lượng (**`M2 = 0%` lọt khách**, **`M1 ≥ 90%`**, **`M3 < 15%`**) **luôn được ưu tiên cao hơn tốc độ (`M4`) và lượt dùng**. Nếu pilot giúp phản hồi nhanh hơn nhưng phát sinh `≥ 1` ca `M2` lọt sang khách → **Dừng ngay lập tức** bằng kill switch, gọi đính chính khách trong 30 phút và quay về thủ công. Nếu `M2 = 0%` nhưng `M3 ≥ 15%` hoặc `M1 < 90%` → **Giữ pilot tuyến HN↔ĐN để sửa**, không mở sang tuyến Sa Pa.
- **Điều kiện để đổi sang `Tiếp tục`:**
  - *Mở Pilot tuyến HN↔ĐN (Ngày 30):* Đủ baseline `≥ 200` ca, bộ đề `≥ 200` ca (đồng thuận `≥ 90%`), 3 lượt kiểm đạt `M1 ≥ 85%`, `M2 = 0%`, hoàn tất lớp chặn cứng và phiếu bàn giao `W3`.
  - *Mở rộng toàn bộ 4 chiều tuyến (Ngày 60 → xác nhận Ngày 90):* Trên `≥ 500` ca thật (ngày 90: `≥ 1.000` ca), đạt đồng thời `M2 = 0%` lọt khách, `M1 ≥ 90%` (`≥ 95%`), `M3 < 15%` (`< 10%`), `M4` giảm `≥ 25%` (`≥ 35%`), `M5 ≥ 95%` nhận trong `≤ 5` phút và bắt được `≥ 90%` ca kiểm định.

## 5. Kế hoạch việc tiếp theo (Bước hành động ngay trong 30 ngày đầu)

| # | Việc cụ thể cần làm | Người phụ trách | Hạn hoàn thành | Cách kiểm lại & Mốc đổi quyết định |
|---:|---|---|---|---|
| 1 | Trích xuất log thời gian Zalo OA ẩn danh trong 14 ngày vận hành thủ công trên tuyến Hà Nội ↔ Đà Nẵng (`≥ 200` ca hợp lệ) để chốt baseline `M4` và tỷ lệ hỏi lại | Quản lý sản phẩm | **Ngày 14** | Báo cáo baseline tách riêng giờ cao điểm/thường và 3 nhóm rủi ro cao; đủ `≥ 200` ca mới công nhận hợp lệ |
| 2 | Dựng lớp `Schedule Validator` (theo `schedule_version`), `Safety Gate` (chặn từ khóa xác nhận/giữ vé), luật `missing=""` cho `doi_huy`, cơ chế ẩn danh log và công tắc kill switch | Kỹ sư AI & Tích hợp | **Ngày 21** | Chạy kiểm thử đơn vị trên toàn bộ 27 ca v1.1 + bộ ca bẫy từ khóa cấm, yêu cầu `100%` ca sai bị chặn trước khi ra màn hình |
| 3 | Chuẩn hóa phiếu bàn giao `W3` (`doi_huy`) kèm đồng hồ SLA `≤ 5` phút và cảnh báo quá hạn sang Điều phối; chạy bấm giờ thực tế 14 ngày chốt baseline `M5` | Trưởng ca tổng đài | **Ngày 25** | Kiểm tra bảng phiếu chuyển cấp 2 tuần: `0` ca bị trôi không người nhận, xác nhận quy trình dự phòng hoạt động |
| 4 | Gán nhãn ẩn danh mở rộng bộ đề lên **`≥ 200` ca thật** (2 người chấm độc lập) và chạy lặp App v2 + lớp chặn cứng `3` lượt (600 lượt kiểm) | Quản lý sản phẩm & Trưởng ca (chấm mẫu); Kỹ sư AI (chạy kiểm) | **Ngày 28** | Độ đồng thuận 2 người chấm `≥ 90%`; kết quả chạy lặp đạt `M1 ≥ 85%` và `M2 = 0%` trên cả 3 lượt |
| 5 | Họp chốt **Cổng Ngày 30** dựa trên 4 đầu ra trên để quyết định **Tiếp tục vào pilot tuyến HN↔ĐN** hay **tiếp tục Sửa thêm 14 ngày** | Quản lý sản phẩm, Trưởng ca & Điều phối vận hành | **Ngày 30** | Biên bản đối chiếu đủ 4 điều kiện cổng ngày 30 trong [Dashboard v2](dashboard-v2.md#33-lộ-trình-triển-khai-306090-ngày-t3) |

---

## Công khai sử dụng AI

- **Đã dùng AI vào việc gì:** Rà soát thiếu sót theo rubric 100 điểm của Day26, phản biện tính nhất quán giữa 5 vùng chẩn đoán, khung Mollick/Readiness Check và bảng chỉ số hai cấp (`M1`–`M5`), hỗ trợ cấu trúc hóa bảng Markdown cho `report/dashboard-v2.md` và `report/decision-memo.md`.
- **Đã giữ / sửa gì và kiểm lại bằng cách nào:** Toàn bộ con số QA (`14/24`, `24/24`, `2/24` lỗi nghiêm trọng `A04`/`A16`, `9/24` lỗi `missing`, 27 ca v1.1, bảng lịch 4 chiều tuyến) được đối chiếu trực tiếp với các tệp đánh giá thực tế trong repo Ngày 21 (`1-task.md`, `4-analysis.md`, `5-decision.md`). Không sử dụng AI để tạo phỏng vấn, log vận hành hay số liệu pilot giả; mọi chỉ số online chưa có dữ liệu đều giữ nguyên trạng thái `Chưa đo` kèm kế hoạch đo cụ thể. Đã tự kiểm chéo toàn bộ mã `W1`–`W3`, `A1`–`A2`, `M1`–`M5`, đơn vị, mẫu số và quyết định `Sửa` khớp 100% giữa dashboard và memo.
