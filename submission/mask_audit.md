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

Trong chế độ `decision`, chỉ 37/1194 token (3.1%) thuộc quyết định cuối cùng của lượt hiện tại (`<tool_call>…</tool_call><|im_end|>`) được tính loss, còn toàn bộ system prompt, mô tả schema tool, tin nhắn người dùng, các bước trước, `<tool_response>` và phần mở đầu `<think>\n\n</think>\n\n` đều bị loại khỏi loss để làm context. Các đoạn tool result (`<tool_response>`) tuyệt đối không được tính loss vì đó là phản hồi từ môi trường/cơ sở dữ liệu chứ không phải đầu ra của model; nếu tính loss lên chúng, model sẽ học cách tự bịa kết quả quan sát (hallucinate observation) thay vì gọi tool và đọc kết quả thật. Nếu dùng chế độ `everything`, cả 1194/1194 token (100%) đều mang loss (bao gồm cả tool result), khiến gradient bị phân tán vào việc học thuộc prompt hệ thống và nội dung môi trường thay vì tập trung vào quyết định gọi tool đúng định dạng và dừng đúng token `<|im_end|>`. Ngoài ra, do chat template của Qwen3 chỉ chèn `<think>\n\n</think>\n\n` vào lượt assistant cuối cùng (render nguyên trajectory chỉ có 1/4 lượt khớp prefix), việc tách mỗi quyết định thành một dòng riêng đảm bảo prompt lúc inference luôn là prefix của chuỗi training (`True`).
