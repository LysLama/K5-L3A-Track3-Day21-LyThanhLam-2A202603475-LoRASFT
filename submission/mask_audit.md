# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Trong chế độ `decision`, chỉ đúng quyết định cuối cùng của assistant (`<tool_call>...assign_vehicle...</tool_call><|im_end|>`, 37/1194 token = 3,1%) được tính loss; toàn bộ system prompt, định nghĩa tool, câu hỏi người dùng, các lượt gọi tool trước đó, cặp thẻ `<think>\n\n</think>` và toàn bộ `<tool_response>` đều bị gán nhãn `-100` để loại khỏi loss. Kết quả tool (`<tool_response>`) tuyệt đối không được tính loss vì đó là dữ liệu phản hồi do môi trường/CSDL bên ngoài trả về chứ không phải token mà model phải sinh ra khi suy luận; nếu tính loss lên đó, model sẽ bị học cách tự bịa kết quả tool thay vì dừng ở `<|im_end|>` để chờ môi trường thực thi. Khi thử `--mode everything`, 100% chuỗi (1194/1194 token) bị đưa vào loss, khiến hơn 96% gradient bị lãng phí vào việc học thuộc system prompt, lịch sử hội thoại và JSON kết quả tool thay vì học chính sách chọn tool và tham số đúng. Ngoài ra, bảng kiểm tra cho thấy nếu render nguyên trajectory trong một dòng thì chỉ 1/4 lượt giữ đúng prefix inference (do chat template của Qwen3 ẩn `<think>` ở các lượt cũ), nên việc tách mỗi quyết định thành một dòng riêng (`eval prompt is a prefix = True`) là bắt buộc để train và inference khớp nhau hoàn toàn.
