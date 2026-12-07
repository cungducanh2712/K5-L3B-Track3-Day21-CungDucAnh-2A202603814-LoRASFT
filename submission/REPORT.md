# LAB 21 · Báo cáo (1 trang)

Nhóm: Cung Đức Anh (cá nhân) · Máy: Colab T4 (Tesla T4, 15 GB) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-CungDucAnh-2A202603814-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1y0pfrU7FaI5NNesS9iqnddLT8piWLlsr?usp=sharing (adapter n21-lora + 3 file GGUF f16 / Q8_0 / Q4_K_M) · Công cụ AI đã dùng: Antigravity

## 1 · Mask audit
Chỉ quyết định cuối của mỗi dòng (`<tool_call>…</tool_call><|im_end|>`) mang loss: 37 / 1194 token ở dòng mẫu, và 3.1% token trên toàn bộ tập train. System prompt, câu hỏi user, lượt assistant trước đó và mọi tool result đều là context. Tool result là lời của thế giới nên không được tính loss, nếu không model sẽ học bịa observation.

## 2 · Train
Config: r=16, α=32, target all-linear, lr 2e-4, 1 epoch (fp16 trên T4) · rows: 1040 (727 trajectory sau lọc verdict và khử trùng; 10,092,544 tham số train, 1.67%) · thời gian: 11.7 phút.
Loss giảm từ 0.645 xuống 0.004 chỉ cho biết model khớp dữ liệu train. Nó không cho biết model làm đúng task trên dev, nên kết luận dựa vào bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 0.95 | 3415 |
| regression: contract còn lại | base → adapted | 0.17 → 0.30 | |

Kết luận: trên contract tool-call, adapter thắng rõ prompt mạnh nhất của base (0.95 so với 0.27) và dùng ít token hơn mỗi task giải được (3415 so với 13283), vì ví dụ nằm trong weights nên prompt ngắn hơn. Trên contract SQL không được train, điểm tăng từ 0.17 lên 0.30, nên không thấy hiện tượng làm hỏng contract khác, nhưng 60 task là mẫu nhỏ.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.97 |
| n21-f16.gguf | 1198.2 | 0.97 |
| n21-Q8_0.gguf | 639.4 | 0.97 |
| n21-Q4_K_M.gguf | 396.7 | 0.90 |

Export f16 và Q8_0 không làm mất điểm; Q4_K_M giảm còn 0.90. GGUF mang chat template (`template_in_gguf: true`). Các số 0.97 và 0.90 đo trên 30 task đầu (`--limit 30`), còn 0.95 ở §3 đo trên 60 task dev, nên hai con số này không so trực tiếp được với nhau.

## 5 · Điều chúng tôi chưa chắc
Chỉ chạy một seed, một lần train, nhiệt độ 0.7 và k = 3. Dev có 60 task mỗi contract, và export chỉ đo trên 30 task, nên chênh lệch 0.97 và 0.90 giữa các bản quantize có thể chỉ là nhiễu. Kết quả đo trên Colab T4 với `--batch 4` (mặc định là 16) để tránh hết bộ nhớ, và máy khác có thể cho số hơi khác. Lần chạy đầu vô tình dùng đường tự do với dữ liệu mẫu `orders.jsonl` (không dùng để nộp); bản đó nằm ở `results_free_reference/` để đối chiếu.
