# Định dạng CSV

## Đầu vào

CSV dùng UTF-8, phân cách bằng dấu phẩy, có tiêu đề và tối đa 10.000 dòng dữ liệu. Dòng tiêu đề là dòng 1.

```csv
pid,arrival_time,burst_time,priority
```

| Cột | Giá trị hợp lệ |
| --- | --- |
| `pid` | Mã tiến trình không rỗng, không trùng và không dùng `IDLE`. |
| `arrival_time` | Số nguyên từ 0 đến 1.000.000. |
| `burst_time` | Số nguyên từ 1 đến 1.000.000. |
| `priority` | Số nguyên từ 0 đến 100. Số càng nhỏ thì ưu tiên càng cao. |

Xem [T01.csv](../tests/data/T01.csv) để đối chiếu tệp hợp lệ.

## Thông báo lỗi

Từ chối mô phỏng nếu dữ liệu sai. Thông báo nêu dòng, cột và lý do khi xác định được vị trí.

| Ca lỗi | Tệp mẫu | Thông báo mẫu |
| --- | --- | --- |
| Tệp rỗng | [T08a_rong.csv](../tests/data/T08a_rong.csv) | File rỗng: không có dòng tiêu đề. |
| Thiếu cột tiêu đề | [T08b_thieu_cot.csv](../tests/data/T08b_thieu_cot.csv) | Dòng 1: tiêu đề phải đúng 4 cột `pid,arrival_time,burst_time,priority`. |
| Thừa cột | [T08c_thua_cot.csv](../tests/data/T08c_thua_cot.csv) | Dòng 3: có 5 cột, cần đúng 4 cột. |
| Ô trống | [T08d_o_trong.csv](../tests/data/T08d_o_trong.csv) | Dòng 3, cột `priority`: không được để trống. |
| Chữ ở cột số | [T08e_chu.csv](../tests/data/T08e_chu.csv) | Dòng 2, cột `arrival_time`: phải là số nguyên (nhận “a”). |
| Số thập phân | [T08f_thap_phan.csv](../tests/data/T08f_thap_phan.csv) | Dòng 2, cột `burst_time`: phải là số nguyên (nhận “2.5”). |
| Số âm | [T08g_so_am.csv](../tests/data/T08g_so_am.csv) | Dòng 4, cột `arrival_time`: phải trong khoảng 0–1.000.000. |
| PID trùng | [T08h_pid_trung.csv](../tests/data/T08h_pid_trung.csv) | Dòng 4, cột `pid`: “P1” trùng với dòng 2. |
| PID dành riêng | [T08i_pid_IDLE.csv](../tests/data/T08i_pid_IDLE.csv) | Dòng 2, cột `pid`: không được là “IDLE”. |
| BT bằng 0 | [T08j_bt_0.csv](../tests/data/T08j_bt_0.csv) | Dòng 3, cột `burst_time`: phải là số nguyên > 0. |
| Priority ngoài phạm vi | [T08k_priority_101.csv](../tests/data/T08k_priority_101.csv) | Dòng 2, cột `priority`: phải trong khoảng 0–100. |

## Đầu ra

Ba tệp trong `output/` dùng UTF-8, dấu phẩy và có tiêu đề. Cột `variant` nhận `non_preemptive` hoặc `preemptive`.

### results.csv

Mỗi dòng là kết quả của một tiến trình trong một biến thể. `start_time` là lúc chạy lần đầu và `completion_time` là lúc hoàn thành.

```csv
variant,pid,arrival_time,burst_time,priority,start_time,completion_time,turnaround_time,waiting_time,response_time
```

### summary.csv

Mỗi biến thể có một dòng. Ghi các giá trị trung bình với hai chữ số thập phân, dùng dấu chấm, ví dụ `4.50`.

```csv
variant,avg_waiting_time,avg_turnaround_time,avg_response_time,max_waiting_time,max_waiting_pid,context_switches
```

### gantt_trace.csv

Mỗi dòng là một đoạn Gantt. `seq` ghi thứ tự đoạn trong biến thể. Cột `pid` có thể là `IDLE`.

```csv
variant,seq,pid,start,end
```
