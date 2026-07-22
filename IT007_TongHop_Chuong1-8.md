# TỔNG HỢP KIẾN THỨC & TRỌNG TÂM ÔN TẬP — IT007 HỆ ĐIỀU HÀNH (Chương 1–8)

> Dựa trên đề cương môn học IT007 (UIT), gồm đúng 8 chương lý thuyết cốt lõi: tổng quan HĐH → cấu trúc HĐH → quản lý tiến trình → định thời CPU → đồng bộ tiến trình → deadlock → quản lý bộ nhớ → bộ nhớ ảo. (Chương 9 – Linux/Windows – là phần mở rộng, không nằm trong phạm vi 8 chương này.)

---

## Chương 1: Tổng quan về Hệ điều hành

**1.1 Định nghĩa:** HĐH là lớp phần mềm trung gian giữa phần cứng và người dùng/ứng dụng, đóng 2 vai trò:
- **Resource allocator** — phân phối CPU, bộ nhớ, thiết bị I/O, tập tin công bằng và hiệu quả
- **Control program** — kiểm soát thực thi chương trình, ngăn lỗi/sử dụng sai tài nguyên

Mục tiêu kép: tiện lợi cho người dùng (*convenience*) và hiệu quả tài nguyên (*efficiency*).

**1.2 Phân loại:** Hệ xử lý theo lô (Batch) · Hệ đa chương (Multiprogrammed) · Hệ chia sẻ thời gian (Time-sharing) · Hệ song song/đa xử lý (Parallel/Multiprocessor) · Hệ phân tán (Distributed) · Hệ thời gian thực (Real-time: hard/soft) · Hệ nhúng/cầm tay.

**1.3 Lịch sử phát triển:** gắn liền các thế hệ phần cứng — từ chưa có HĐH → xử lý theo lô → đa chương → chia sẻ thời gian → HĐH hiện đại.

🎯 **Trọng tâm:** thuộc định nghĩa + 2 vai trò của HĐH; phân biệt rạch ròi **đa chương vs. chia sẻ thời gian** (rất hay bị nhầm). Đây là chương lý thuyết nền, thường ra ở dạng trắc nghiệm khái niệm.

---

## Chương 2: Cấu trúc hệ điều hành

**2.1 Thành phần:** quản lý tiến trình, bộ nhớ chính, tập tin, hệ thống I/O, bộ nhớ phụ, mạng, bảo vệ, thông dịch lệnh (shell).

**2.2 Dịch vụ cung cấp:** thực thi chương trình, thao tác I/O, thao tác tập tin, giao tiếp, phát hiện lỗi, cấp phát tài nguyên, tính cước, bảo vệ & an ninh.

**2.3 Lời gọi hệ thống (System call):** giao diện để chương trình người dùng yêu cầu dịch vụ HĐH; chuyển từ **user mode → kernel mode**; tham số truyền qua thanh ghi/bảng/ngăn xếp. Các nhóm: quản lý tiến trình, quản lý tập tin, quản lý thiết bị, bảo trì thông tin, giao tiếp, bảo vệ.

**2.4 Chương trình hệ thống (System program):** quản lý tập tin, xem trạng thái hệ thống, soạn thảo, compiler/loader, giao tiếp, dịch vụ nền — **khác với system call** (system call là API cấp thấp, system program là chương trình chạy sẵn có dùng system call).

**2.5 Cấu trúc hệ thống:** đơn giản (MS-DOS) · phân lớp (layered) · microkernel · module (loadable kernel modules) · lai (hybrid — macOS/Android).

🎯 **Trọng tâm:** phân biệt **System Call vs. System Program**; hiểu cơ chế user/kernel mode; so sánh ưu-nhược các kiểu cấu trúc HĐH.

---

## Chương 3: Quản lý tiến trình

**3.1 Khái niệm:** tiến trình = chương trình đang thực thi (text, PC, thanh ghi, stack, data, heap); phân biệt **process** (động) vs **program** (tĩnh).

**3.2 Trạng thái tiến trình:** **New → Ready → Running → Waiting → Terminated**, với các chuyển đổi: dispatch, preempt hết time-slice, chờ I/O, I/O hoàn tất, kết thúc.

**3.3 PCB (Process Control Block):** lưu trạng thái, PC, thanh ghi, thông tin định thời, thông tin bộ nhớ, thông tin tính cước, trạng thái I/O.

**3.4 Định thời tiến trình:** hàng đợi Job/Ready/Device; bộ định thời **long-term** (nạp job, quyết định mức đa chương), **short-term** (chọn tiến trình chạy kế — chạy rất thường xuyên), **medium-term** (swapping); **context switch** là overhead thuần túy.

**3.5 Tác vụ trên tiến trình:** tạo (process creation — fork, cây tiến trình cha/con, chia sẻ tài nguyên) và kết thúc (exit, abort).

**3.6 Giao tiếp liên tiến trình (IPC):** **shared memory** (nhanh, cần đồng bộ) vs **message passing** (send/receive, trực tiếp/gián tiếp, blocking/non-blocking).

**3.7 Tiểu trình (Thread):** đa luồng chia sẻ code/data nhưng có stack/thanh ghi riêng; lợi ích: đáp ứng nhanh, tiết kiệm chi phí tạo/chuyển đổi; user-level vs kernel-level thread; mô hình Many-to-One, One-to-One, Many-to-Many.

🎯 **Trọng tâm:** thuộc **sơ đồ 5 trạng thái tiến trình** (hay bị yêu cầu vẽ/giải thích); phân biệt rõ **Process vs Thread**. Chương nền bắt buộc trước khi học chương 4, 5.

---

## Chương 4: Định thời CPU ⭐ *(trọng điểm giữa kỳ)*

**Khái niệm nền:** chu kỳ CPU–I/O burst; định thời **preemptive** vs **non-preemptive**; dispatcher. Tiêu chuẩn đánh giá: CPU utilization, throughput (tối đa hóa) — turnaround time, waiting time, response time (tối thiểu hóa).

**Các giải thuật định thời — phần quan trọng nhất chương:**

| Giải thuật | Đặc điểm |
|---|---|
| **FCFS** | Non-preemptive, đơn giản, dễ gây *convoy effect* |
| **SJF** | Chọn burst ngắn nhất, non-preemptive, tối ưu waiting time nhưng khó biết trước burst |
| **SRTF** | Bản preemptive của SJF |
| **Priority** | Theo độ ưu tiên; nguy cơ *starvation* → khắc phục bằng *aging* |
| **Round Robin (RR)** | Preemptive, dùng *time quantum*; công bằng, hợp time-sharing; quantum quá nhỏ/lớn đều có vấn đề |
| **HRRN** | Non-preemptive, ưu tiên theo response ratio = (chờ+burst)/burst — cân bằng FCFS/SJF |
| **Multilevel Queue** | Nhiều hàng đợi cố định theo loại tiến trình, mỗi hàng 1 giải thuật riêng |
| **Multilevel Feedback Queue** | Như trên nhưng tiến trình di chuyển linh hoạt giữa các hàng đợi |

**Mở rộng:** định thời tiểu trình, đa bộ xử lý, thời gian thực, và trên HĐH thực tế.

🎯 **Trọng tâm:** đề giữa kỳ tự luận **luôn ra dạng vẽ giản đồ Gantt + tính waiting/turnaround/response time trung bình** — phải thành thạo tối thiểu FCFS, SJF, SRTF, Priority, RR. Nắm rõ ưu/nhược điểm và ngữ cảnh áp dụng.

---

## Chương 5: Liên lạc & Đồng bộ hóa tiến trình ⭐ *(trọng điểm cuối kỳ)*

**Vấn đề tranh chấp:** *race condition* — kết quả phụ thuộc thứ tự thực thi khi truy xuất dữ liệu chung. **Miền găng (Critical Section)** cần 3 điều kiện: **Mutual Exclusion**, **Progress**, **Bounded Waiting**.

**Nhóm Busy Waiting** (tốn CPU khi chờ):
- *Phần mềm:* biến cờ hiệu đơn giản (sai) → giải thuật kiểm tra luân phiên (vi phạm Progress) → **giải pháp Peterson** (đúng cho 2 tiến trình) → **giải pháp Bakery** (mở rộng cho N tiến trình)
- *Phần cứng:* cấm ngắt (chỉ dùng được 1 CPU) → **chỉ thị TSL** (Test-and-Set-Lock, lệnh nguyên tử)

**Nhóm Sleep & Wakeup** (không tốn CPU khi chờ):
- **Semaphore:** biến nguyên, chỉ thao tác qua 2 phép toán nguyên tử **P (wait)** và **V (signal)**; binary semaphore (mutual exclusion) vs counting semaphore (quản lý số lượng tài nguyên)
- **Monitor:** cấu trúc ngôn ngữ cấp cao, tự đảm bảo mutual exclusion, dùng *condition variable* (wait/signal) để đồng bộ thứ tự

**Bài toán đồng bộ kinh điển — rất hay ra thi:**
- **Producer–Consumer** (Bounded Buffer): 2 counting semaphore (empty, full) + 1 mutex
- **Readers–Writers**: nhiều reader đọc đồng thời, writer cần độc quyền
- **Dining Philosophers** (5 triết gia): minh họa deadlock + đói tài nguyên → nối sang chương 6

🎯 **Trọng tâm:** nắm chắc 3 điều kiện của Critical Section; **thành thạo dùng semaphore (P/V)** giải ít nhất 1 bài toán kinh điển; phân biệt busy-waiting (Peterson/Bakery/TSL) với sleep-and-wakeup (semaphore/monitor). Đây là 1 trong 2 chương chiếm trọng số lớn nhất ở đề cuối kỳ.

---

## Chương 6: Deadlock (Tắc nghẽn) ⭐ *(trọng điểm tự luận cuối kỳ)*

**Định nghĩa:** tập tiến trình bị block vĩnh viễn, mỗi tiến trình giữ tài nguyên và chờ tài nguyên do tiến trình khác trong tập giữ.

**4 điều kiện cần (phải xảy ra đồng thời):**
1. **Mutual Exclusion** — tài nguyên không chia sẻ được
2. **Hold and Wait** — giữ tài nguyên này, chờ xin thêm tài nguyên khác
3. **No Preemption** — tài nguyên không bị thu hồi cưỡng bức
4. **Circular Wait** — tồn tại chuỗi vòng chờ lẫn nhau

**Đồ thị cấp phát tài nguyên (RAG):** đỉnh tiến trình/tài nguyên, cạnh request/assignment; **có chu trình → khả năng deadlock** (chắc chắn nếu mỗi loại tài nguyên chỉ 1 instance).

**Phương pháp giải quyết:**
- **Prevention** — phá vỡ 1 trong 4 điều kiện cần
- **Avoidance** — **Giải thuật Banker**: Safety Algorithm (kiểm tra hệ thống ở safe state) + Resource-Request Algorithm (kiểm tra 1 yêu cầu cụ thể có an toàn không)
- **Detection** — cho phép xảy ra, dùng thuật toán kiểu Banker (không cần nhu cầu tối đa) để phát hiện định kỳ
- **Recovery** — hủy tiến trình (process termination) hoặc thu hồi tài nguyên (resource preemption)
- Phương pháp kết hợp theo từng lớp tài nguyên

🎯 **Trọng tâm:** **Giải thuật Banker là trọng tâm số 1** — gần như chắc chắn có trong đề tự luận cuối kỳ (cả Safety Algorithm lẫn Resource-Request Algorithm). Thuộc 4 điều kiện cần. Phân biệt rõ Prevention – Avoidance – Detection.

---

## Chương 7: Quản lý bộ nhớ

**Địa chỉ nhớ:** logic/virtual (CPU sinh ra) vs physical (thực trên RAM); **MMU** ánh xạ lúc runtime; binding: compile time / load time / **execution time** (phổ biến nhất, cần hỗ trợ phần cứng).

**Mô hình quản lý:**
- **Cấp phát liên tục:** phân vùng tĩnh (đơn giản, gây **phân mảnh nội**) vs phân vùng động (First-fit/Best-fit/Worst-fit, gây **phân mảnh ngoại** → cần *compaction*)
- **Cơ chế phân trang (Paging):** chia bộ nhớ vật lý thành *frame*, không gian logic thành *page* cùng kích thước; địa chỉ logic = (page number, offset); **page table** ánh xạ page→frame; **TLB** tăng tốc tra bảng — giải quyết triệt để phân mảnh ngoại

**Swapping:** đưa tạm tiến trình ra/vào đĩa để tăng mức độ đa chương.

🎯 **Trọng tâm:** **Cơ chế phân trang** là nền tảng bắt buộc cho chương 8 — phải biết tính đổi địa chỉ logic ↔ vật lý qua bảng trang. Phân biệt phân mảnh nội vs ngoại; so sánh First/Best/Worst-fit.

---

## Chương 8: Bộ nhớ ảo ⭐ *(trọng điểm tự luận cuối kỳ)*

**Tổng quan:** cho phép thực thi tiến trình có không gian địa chỉ lớn hơn bộ nhớ vật lý, chỉ giữ trong RAM phần đang thực sự dùng.

**Cài đặt:**
- **Phân trang theo yêu cầu (Demand Paging):** chỉ nạp trang khi thực sự truy xuất (lazy loading), dùng bit valid/invalid
- **Page Fault:** truy xuất trang chưa có trong bộ nhớ → HĐH tìm frame trống/chọn trang thay thế → nạp từ đĩa → cập nhật page table
- **Các giải thuật thay trang:**
  - **FIFO** — thay trang cũ nhất; đơn giản nhưng có thể gặp *Belady's Anomaly*
  - **OPT (Optimal)** — thay trang lâu nhất mới dùng lại trong tương lai; ít page fault nhất nhưng không cài đặt được thực tế, dùng làm chuẩn so sánh
  - **LRU** — thay trang lâu nhất *chưa* dùng gần đây; xấp xỉ tốt cho OPT, cài đặt bằng counter/stack

**Cấp phát frame:** equal vs proportional allocation; global vs local replacement.

**Thrashing:** tiến trình dành phần lớn thời gian paging thay vì thực thi do thiếu frame → hiệu năng sụt giảm nghiêm trọng; liên hệ working-set model.

**Phân đoạn theo yêu cầu (Demand Segmentation):** tương tự demand paging nhưng đơn vị là *segment* kích thước thay đổi.

🎯 **Trọng tâm:** phải thành thạo **tính số page fault theo 1 chuỗi tham chiếu trang bằng FIFO/LRU/OPT** — gần như chắc chắn ra ở đề tự luận cuối kỳ. Hiểu rõ nguyên nhân Thrashing. Nắm chắc khái niệm Demand Paging/Page Fault cho phần trắc nghiệm.

---

## TRỌNG TÂM ÔN THI THEO CẤU TRÚC ĐÁNH GIÁ MÔN HỌC

| Thành phần | Tỷ lệ | Phạm vi & trọng tâm |
|---|---|---|
| **A1. Quá trình** | 15% | Điểm danh + phát biểu/bài tập lớp + 2 bài kiểm tra 15' (giải thuật định thời — ch.4; đồng bộ + Banker — ch.5,6) |
| **A2. Giữa kỳ** | 15% | Ch.1–4. Trắc nghiệm khái niệm ch.1-4; **tự luận: giản đồ + tính toán FCFS/SRTF và SJF/RR** |
| **A3. Thực hành** | 20% | 6 bài lab: Ubuntu/VirtualBox, lập trình C shell Linux, tiến trình/tiểu trình, mô phỏng giải thuật định thời, semaphore/mutex, giải thuật thay trang |
| **A4. Cuối kỳ** | 50% | Ch.5–9. Trắc nghiệm: race condition & đồng bộ (ch.5), deadlock (ch.6), quản lý bộ nhớ (ch.7), bộ nhớ ảo (ch.8). **Tự luận: giải thuật Banker (ch.6) + giải thuật thay trang FIFO/LRU/OPT (ch.8)** |

## ✅ Checklist kỹ năng bắt buộc trước khi thi

- [ ] Vẽ giản đồ Gantt + tính waiting/turnaround/response time cho FCFS, SJF, SRTF, Priority, RR, HRRN
- [ ] Giải ít nhất 1 bài toán đồng bộ kinh điển bằng semaphore (Producer-Consumer / Readers-Writers / Dining Philosophers)
- [ ] Chạy tay được giải thuật Banker (Safety Algorithm + Resource-Request Algorithm)
- [ ] Tính số page fault cho 1 chuỗi tham chiếu trang bằng FIFO, LRU, OPT
- [ ] Vẽ và giải thích sơ đồ 5 trạng thái tiến trình
- [ ] Vẽ đồ thị cấp phát tài nguyên (RAG), xác định chu trình deadlock
- [ ] Phân biệt: Process vs Thread · System Call vs System Program · Prevention vs Avoidance vs Detection · Paging (ch.7) vs Demand Paging (ch.8)

---
*Tài liệu chính: Trần Hạnh Nhi, Lê Khắc Nhiên Ân — Giáo trình Hệ điều hành (ĐHQG TP.HCM). Tham khảo: Silberschatz, Galvin, Gagne — Operating System Concepts, 10th ed.*
