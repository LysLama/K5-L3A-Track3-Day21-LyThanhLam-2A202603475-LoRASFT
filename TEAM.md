# LAB 21 · Nhóm

Tên nhóm: Cá nhân (Lý Thanh Lâm) · Lớp: L3A · Repo: K5-L3A-Track3-Day21-LyThanhLam-2A202603475-LoRASFT

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | Lý Thanh Lâm (trưởng nhóm) | 2A202603475 | Thực hiện toàn bộ CP1–CP4, export GGUF và viết báo cáo | sẽ nộp sau khi push |

# Cá nhân

## LyThanhLam-2A202603475

- Checkpoint đã làm: CP1 / CP2 / CP3 / CP4 (+ bonus `--no-template-kwargs`)
- Đã làm gì: Thực hiện trọn bộ quy trình LoRA SFT trên đường LogiX: chạy mask audit (`decision` vs `everything`) và phân tích cơ chế loại `<tool_response>` ở CP1; huấn luyện live LoRA adapter `adapters/n21-lora` cho `Qwen/Qwen3-0.6B` trên contract `tool` ở CP2; đánh giá công bằng `base` (zero + few) vs `adapted` cùng đo regression trên `sql` ở CP3; merge, convert và kiểm thử round-trip GGUF (`f16`, `Q8_0`, `Q4_K_M`) kèm thí nghiệm bonus `--no-template-kwargs` ở CP4 và hoàn thiện báo cáo.
- Đóng góp: 100%
