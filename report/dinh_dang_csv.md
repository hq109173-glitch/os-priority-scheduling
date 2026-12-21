# Định dạng CSV

## Đầu vào

Tệp dùng UTF-8, có hàng tiêu đề và tối đa 10.000 dòng dữ liệu. Thứ tự cột:

```csv
pid,arrival_time,burst_time,priority
```

| Cột | Giá trị hợp lệ |
| --- | --- |
| `pid` | Mã tiến trình không rỗng, không trùng. Mã `IDLE` dành cho đoạn CPU rảnh. |
| `arrival_time` | Số nguyên từ 0 đến 1.000.000. |
| `burst_time` | Số nguyên từ 1 đến 1.000.000. |
| `priority` | Số nguyên từ 0 đến 100. Số càng nhỏ thì độ ưu tiên càng cao. |

Xem bộ dữ liệu mẫu [T01](../tests/data/T01.csv).

## Thông báo lỗi

Báo vị trí và lý do cụ thể. Chỉ chạy mô phỏng khi dữ liệu hợp lệ.

| Tình huống | Thông báo mẫu |
| --- | --- |
| Tệp rỗng | Tệp CSV rỗng. Cần có tiêu đề và ít nhất một tiến trình. |
| Sai tiêu đề | Dòng 1, cột 2 phải là `arrival_time`. |
| Thiếu hoặc thừa cột | Dòng 3 có 3 cột. Cần đúng 4 cột. |
| Ô trống | Dòng 3, cột `pid` không được để trống. |
| PID trùng | Dòng 4, cột `pid`: `P1` đã xuất hiện ở dòng 2. |
| PID dành riêng | Dòng 3, cột `pid`: `IDLE` dành cho đoạn CPU rảnh. |
| Sai kiểu số | Dòng 3, cột `arrival_time` phải là số nguyên. |
| Số ngoài phạm vi | Dòng 3, cột `burst_time` phải từ 1 đến 1.000.000. |
| Quá giới hạn | Dòng 10002 vượt giới hạn 10.000 dòng dữ liệu. |

## Đầu ra đề xuất

Cả ba tệp dùng UTF-8 và có hàng tiêu đề. Cột `algorithm` dùng `non_preemptive` hoặc `preemptive`.

| Tệp | Nội dung mỗi dòng |
| --- | --- |
| `results.csv` | Kết quả của một tiến trình trong một thuật toán. |
| `summary.csv` | Các chỉ số tổng hợp của một thuật toán. |
| `gantt_trace.csv` | Một đoạn Gantt của một thuật toán, gồm cả đoạn `IDLE` nếu có. |

**`results.csv`**

```csv
algorithm,pid,arrival_time,burst_time,priority,start_time,completion_time,waiting_time,turnaround_time,response_time
```

**`summary.csv`**

```csv
algorithm,avg_wt,avg_tat,avg_rt,max_wt,context_switches
```

**`gantt_trace.csv`**

```csv
algorithm,pid,start_time,end_time
```

Trong `results.csv`, `start_time` là mốc chạy lần đầu và `completion_time` là mốc hoàn thành. Trong `gantt_trace.csv`, `start_time` và `end_time` là hai mốc của từng đoạn. Số trung bình trong CSV dùng dấu chấm thập phân. Giao diện hiển thị các giá trị trung bình với hai chữ số thập phân.
