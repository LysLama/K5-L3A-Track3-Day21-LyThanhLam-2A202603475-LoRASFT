# LAB 21 · Báo cáo (1 trang)

Nhóm: Lý Thanh Lâm (2A202603475) · Máy: CPU (Intel Core i5-12500H, fp32) · Adapter: live do nhóm train (`adapters/n21-lora`)
Đường: LogiX · Model: `Qwen/Qwen3-0.6B`
Repo: `K5-L3A-Track3-Day21-LyThanhLam-2A202603475-LoRASFT` · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://github.com/LysLama/K5-L3A-Track3-Day21-LyThanhLam-2A202603475-LoRASFT/releases/tag/v1.0-artifacts · Công cụ AI đã dùng: Antigravity (hỗ trợ chạy pipeline, cấu hình `llama.cpp` Windows và rà soát đối chiếu số liệu từ `results/`; toàn bộ số liệu đo trực tiếp, không tự sinh)

## 1 · Mask audit
Ở chế độ `decision`, chỉ duy nhất quyết định cuối cùng của assistant (`<tool_call>...assign_vehicle...</tool_call><|im_end|>`, **37 / 1194 token = 3,1%**) được tính loss; toàn bộ system prompt, định nghĩa tool, câu hỏi người dùng, các lượt gọi tool trước đó, cặp thẻ `<think>\n\n</think>` và toàn bộ `<tool_response>` bị gán nhãn `-100` để loại khỏi loss (so với `106` token ở `all-assistant` và `1194/1194 = 100,0%` ở `everything`). Kết quả tool (`<tool_response>`) không được tính loss vì đó là phản hồi do môi trường/CSDL bên ngoài trả về, không phải token model cần sinh; tính loss lên đó khiến model học bịa kết quả tool thay vì dừng ở `<|im_end|>`. Việc tách mỗi quyết định thành một dòng riêng giữ `eval prompt is a prefix = True` cho mọi bước, thay vì chỉ `1/4` lượt khớp khi render nguyên trajectory.

## 2 · Train
Config: `r = 16`, `α = 32`, `dropout = 0.05`, `target_modules = all-linear` (`10.092.544 / 606.142.464` tham số trainable = `1,67%`), `lr = 2e-4` (cosine, `warmup_steps = 10`), `effective_batch = 8`, `epochs = 0.1` (`13` steps, `seed = 21`), `max_length = 1536`, contract `tool` · rows: `1040` (từ `1058` trajectory → lọc `verdict.ok` còn `782` → dedupe còn `727`; tách chặt theo `task_id`: `360` train `tool` / `60` dev `tool`, 0 leak; `34.400 / 1.118.648` token supervised = `3,1%`) · thời gian: `32,8` phút (trước đó smoke test 32 rows chạy hết `9,3` phút, `train_loss = 0.6816`).
Train loss giảm từ `0.6411` (step 5) xuống `0.3377` (step 10), trung bình `train_loss = 0.4266`, cho thấy adapter học khớp phân phối nhãn trên tập train; tuy nhiên không dùng loss để kết luận hay chọn adapter vì loss chỉ đo teacher-forcing một bước, không phản ánh lỗi suy luận đa bước, sai tham số tool hay suy giảm trên tập held-out dev.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

Đo `live` trên cùng 10 dev `tool` task IDs và 10 dev `sql` task IDs (`--limit 10 --k 3`). Base được đo đủ hai mode `zero` (`pass^3 = 0.30`, `5929 tok/solved`) và `few` (`pass^3 = 0.40`, `9656 tok/solved`), chọn `few` làm baseline mạnh nhất.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.40 | 9656 |
| adapted | zero | 0.50 | 4515 |
| regression: contract còn lại (`sql`) | base → adapted (`few`) | 0.30 → 0.20 | 1278 → 2230 |

Kết luận: Adapter train live trên contract `tool` thắng prompt mạnh nhất của base (`few`) thêm `+0.10` `pass^3` (`0.40 → 0.50`; `pass^1`: `0.40 → 0.57`) đồng thời giảm `53,2%` tổng token trên mỗi task giải được (`9656 → 4515`) nhờ không cần gắn ví dụ few-shot trong prompt. Đổi lại, contract không được train (`sql`) chịu regression rõ rệt (`pass^3`: `0.30 → 0.20`, `delta = -0.10`; `pass^1`: `0.40 → 0.23`, `tok/solved`: `1278 → 2230`), xác nhận sự đánh đổi giữa chuyên môn hoá trên một contract và năng lực tổng quát ở contract còn lại.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.50 |
| `n21-f16.gguf` | 1198.2 | 0.50 |
| `n21-Q8_0.gguf` | 639.4 | 0.50 |
| `n21-Q4_K_M.gguf` | 396.7 | 0.50 |

Chạy round-trip qua `llama.cpp` build `b12977` trên đúng 10 dev `tool` task IDs (`k = 3`, `same_task_ids = true`) cho thấy export và quantization không làm giảm `pass^3`: cả `f16`, `Q8_0` và `Q4_K_M` đều giữ `0.50` với `format = 1.00`. `n21-Q8_0.gguf` (`639,4 MB`, `4510 tok/solved`) đạt hiệu năng gần như y hệt `f16` (`4606 tok/solved`), còn `n21-Q4_K_M.gguf` nén dung lượng 3× (`396,7 MB`) nhưng tốn nhiều token hơn (`6245 tok/solved`) do phát sinh thêm lượt gọi ở vài episode. Chat template Qwen3 (`4168` ký tự) có được nhúng trực tiếp trong GGUF (`template_in_gguf = true`).

**Thí nghiệm bonus (`+2` điểm) — `--no-template-kwargs`** (`results/export_no_template_kwargs.json`): Khi bỏ `chat_template_kwargs` (`template_kwargs_sent = false`), dù `template_in_gguf` vẫn là `true`, cả `n21-f16.gguf` và `n21-Q4_K_M.gguf` đều sụp `pass^3` từ `0.50` xuống `0.00` (`pass^1` tụt còn `0.07` và `0.03`, `format` giảm còn `0.80` và `0.79`, `tok/solved` tăng vọt lên `18823` và `35350`). Lý do là template mặc định của Qwen3 bật thinking mode (`enable_thinking=True`) khi không truyền kwargs, làm mất tiền tố `<think>\n\n</think>` khớp lúc train và khiến model sinh chuỗi suy luận dài cạn ngân sách token trước khi xuất `<tool_call>` hợp lệ.

## 5 · Điều chúng tôi chưa chắc
- **Train rút gọn trên CPU (`0.1` epoch):** Do chạy trên CPU `fp32` (~2,2 phút/step, 1 epoch đầy đủ 130 steps mất ~4,8 giờ), adapter được train `0.1` epoch (`13` steps / ~104 lượt mẫu) thay vì `1.0` epoch đầy đủ; kết quả tăng điểm `tool` và mức regression trên `sql` có thể thay đổi nếu train trọn 1 epoch trên GPU.
- **Kích thước mẫu dev nhỏ (`--limit 10`, `k = 3`):** Chỉ đánh giá 10/60 dev task cho mỗi contract nên mỗi task tương ứng `0.10` điểm `pass^3`, phương sai còn lớn và chưa đại diện hết toàn bộ 60 task.
- **Một seed và chưa đo `many`-shot:** Toàn bộ thí nghiệm dùng một `seed = 21` và mới so sánh `zero` với `few` cho base (chưa bật `--many`), nên chưa có khoảng tin cậy qua nhiều seed.
- **Khác biệt runtime trước/sau export:** Bước 3 chạy PyTorch `HFBackend` (`fp32`) còn bước 4 chạy `llama-server` (`b12977`) với bộ sampling khác nhau, nên chênh lệch nhỏ ở `pass^1` (`0.57` vs `0.60`) và `tok/solved` mang ảnh hưởng hỗn hợp của cả runtime lẫn quantization.
