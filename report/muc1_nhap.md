# 1. Bối cảnh và mô hình

## 1.1. Tổng quan bài toán
Đề tài **OS_SCH_03** tập trung vào thuật toán lập lịch CPU theo độ ưu tiên (**Priority Scheduling**) cho hai biến thể **Non-preemptive** và **Preemptive**, nhằm mô phỏng cách điều phối tiến trình và so sánh các chỉ số hiệu năng.

## 1.2. Thuật ngữ và quy ước
* **PID**: Mã định danh tiến trình (ví dụ: `P1`, `P2`).
* **AT (Arrival Time)**: Thời điểm tiến trình vào hàng đợi sẵn sàng.
* **BT (Burst Time)**: Tổng thời gian CPU cần thiết để hoàn tất tiến trình.
* **Priority**: Độ ưu tiên (số nhỏ hơn biểu thị độ ưu tiên cao hơn).
* **ST (Start Time)** / **CT (Completion Time)**: Thời điểm bắt đầu / hoàn thành.
* **TAT (Turnaround Time)** = `CT - AT`; **WT (Waiting Time)** = `TAT - BT`; **RT (Response Time)** = `ST - AT`.

## 1.3. Giả định và xử lý hòa
* Khi bằng độ ưu tiên, xét `AT` đến trước; nếu vẫn bằng, xét thứ tự tự nhiên của `PID` (`P2` trước `P10`).
* Đối chiếu thuật ngữ và khái niệm với giáo trình [1], slide môn học [2], đặc tả đề tài [3] và tài liệu Python [4].

## 1.4. Input, Output và phạm vi mô phỏng
* **Input**: Danh sách tiến trình (`PID`, `AT`, `BT`, `Priority`) và chế độ lập lịch (`non-preemptive` / `preemptive`).
* **Output**: Bảng chỉ số từng tiến trình, giá trị trung bình, chuỗi Gantt (`gantt_trace.csv`) và bảng tổng hợp (`results.csv`, `summary.csv`).
* **Phạm vi**: Mô phỏng trên tập dữ liệu kiểm thử của nhóm, chưa bao gồm I/O blocking phức tạp ngoài đặc tả.
