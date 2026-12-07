# LAB 21 · Báo cáo (1 trang)

Cá nhân: Nguyễn Lâm Tùng (2A202603854) · Máy: Google Colab Tesla T4 GPU (CP2–CP4), CPU local (CP1) · Adapter: live do học viên tự train (`adapters/n21-lora`)
Đường: LogiX (dữ liệu & benchmark LogiX-VN mặc định) · Model: `Qwen/Qwen3-0.6B`
Repo: `K5-L3B-Track3-Day21-NguyenLamTung-2A202603854-LoRASFT` · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1OnByHzTHrHCjc59n4MzqJA6T3raL_1sc?usp=sharing · Công cụ AI đã dùng: Antigravity (hỗ trợ đọc yêu cầu, xử lý lỗi OOM trên Colab và rà soát trình bày; toàn bộ số liệu lấy trực tiếp từ `results/`)

## 1 · Mask audit
Ở chế độ `decision` trên mẫu `A-0002` (decision 3/4), chỉ 37 / 1,194 token (3.1%) thuộc quyết định cuối (`<tool_call>…</tool_call><|im_end|>`) được tính loss; toàn bộ system prompt, schema tool, câu hỏi người dùng, các lượt trước, `<tool_response>` và `<think>\n\n</think>\n\n` bị loại khỏi loss. Tool result tuyệt đối không mang loss vì đó là phản hồi từ môi trường (nếu tính loss lên nó, model sẽ học cách tự bịa observation). Ngoài ra, tách mỗi quyết định thành một dòng đảm bảo prompt lúc inference luôn là prefix của chuỗi train (`prompt_alignment_ok = true`, so với chỉ 1/4 lượt khớp nếu render nguyên trajectory).

## 2 · Train
Config: `r = 16`, `α = 32`, `dropout = 0.05`, `target_modules = all-linear`, `lr = 2e-4`, `epochs = 1.0`, `effective_batch = 8`, `seed = 21` (`fp16` trên Tesla T4) · rows: `1,040` (từ `1,058` → `782` PASS → `727` sau khử trùng; `3.08%` token được tính loss; split theo `task_id`, `assert_no_leak` đảm bảo 0 task dev lọt vào train; `10,092,544 / 606,142,464` tham số trainable = `1.67%`) · thời gian: `11.5` phút (`692.7s`, 130 steps).
Train loss giảm từ `0.6462` (step 5) xuống `0.0039` (step 130), nhưng loss chỉ phản ánh độ khớp từng token trên tập train chứ không chứng minh model gọi đúng chuỗi tool và đạt đúng state cuối SQLite trên tập dev, nên chỉ dùng kết quả held-out ở bước 3 để kết luận.

## 3 · Base vs adapted trên cùng 60 dev task IDs mỗi contract (k = 3, tất cả run đều `live`)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (thắng zero: pass^3 = 0.07) | 0.27 (0.2667) | 13283 |
| adapted | zero | 1.00 (1.0) | 3396 |
| regression: contract B (SQL) | base (few) → adapted (few) | 0.17 (0.1667) → 0.27 (0.2667) | 1816 → 1503 |

Kết luận: LoRA SFT thắng vượt trội baseline prompt mạnh nhất của base (`few`) trên contract A (`tool`), đưa `pass^3` từ `0.27` lên `1.00` (cả 60/60 dev task đều qua đủ 3 lượt) đồng thời giảm ~74% lượng token tiêu thụ mỗi lượt giải được (`13283 → 3396`, nhờ không cần 4 ví dụ dài trong prompt). Trên contract không được train (SQL), adapter không gây suy giảm mà tăng thêm `+0.10` `pass^3` (`0.17 → 0.27`, format đúng tăng từ `0.68` lên `0.91`), đánh đổi chính là chi phí train/lưu trữ adapter và bước export sang định dạng suy luận.

## 4 · Export (30 dev task IDs đầu tiên, k = 3, `same_task_ids = true`)
| file | MB | pass^k |
|---|---|---|
| trước export (HF · cùng 30 task) | — | 1.00 (1.0) |
| `n21-f16.gguf` | 1198.2 | 0.97 (0.9667) |
| `n21-Q8_0.gguf` | 639.4 | 0.97 (0.9667) |
| `n21-Q4_K_M.gguf` | 396.7 | 0.93 (0.9333) |

Chat template có nằm sẵn trong file GGUF (`template_in_gguf = true`, 4,168 ký tự) và tỷ lệ đúng format giữ nguyên `1.00` ở cả ba file. Tuy nhiên, khi phục vụ qua `llama-server`, `pass^3` giảm nhẹ `-0.033` ở `f16`/`Q8_0` (`1.00 → 0.97`, `pass^1 = 0.9889`) và giảm `-0.067` ở `Q4_K_M` (`1.00 → 0.93`, `pass^1 = 0.9556`, đổi lại dung lượng giảm 3 lần còn `396.7 MB`), cho thấy khác biệt runtime và lượng tử hoá vẫn làm mất một phần nhỏ độ ổn định.

## 5 · Điều chúng tôi chưa chắc
Phép đo chỉ chạy một seed huấn luyện (`seed = 21`), `k = 3`, `temperature = 0.7`, trên 60 dev task synthetic (và slice 30 task ở bước export do giới hạn thời gian GPU Colab T4), nên điểm `1.00` trên LogiX-VN chưa khẳng định khả năng tổng quát hoá với dữ liệu thực tế hoặc luật vận hành mới. Ngoài ra, do thời gian chạy GPU hạn chế, chúng tôi chưa so sánh thêm `base · many` (many-shot) và chưa hoàn thành thí nghiệm bonus `--no-template-kwargs`.
