# Bài làm Ngày 27 · FinOps

Họ tên: Khuất Duy Hiếu
Mã sinh viên: 2A202603383

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

Output (`cost_ledger.txt`): RAG Sonnet $0.0214; A · Sonnet $0.0100/call, $0.1652/resolved ticket; B · Haiku $0.0005/call, $0.6486/resolved ticket.

1. Per call, B (Haiku) rẻ hơn A **20 lần** ($0.0005 so với $0.0100). Per resolved ticket, B lại đắt hơn **≈3.9 lần** ($0.6486 so với $0.1652). Tổng cost của B trên 100 ticket là $45.40: model $0.20 (400 call × $0.0005), tool $0.20, còn **human escalation $45.00** (30 ticket × $1.50), tức ≈99% cost. A chỉ có 8 ticket escalate ($12) nhưng chia cho 92 ticket resolved.
2. Gọi h là cost escalation. A = (3.00 + 0.20 + 8h)/92, B = (0.20 + 0.20 + 30h)/70. Cho bằng nhau: 70(3.2 + 8h) = 92(0.4 + 30h) → 224 + 560h = 36.8 + 2760h → **h ≈ $0.085/ticket**. Chỉ khi escalation rẻ hơn khoảng 8.5 cent thì Haiku mới hoà vốn, thực tế một lượt người xử lý đắt hơn nhiều, nên A thắng.
3. "Requests served" và "per token" chỉ đo phía input của hệ thống, không đo kết quả. Model rẻ có thể cần nhiều call hơn (retry, loop dài hơn) và giải quyết ít ticket hơn, đẩy chi phí sang tool và người xử lý, những khoản không nằm trong hoá đơn LLM. Dashboard per token sẽ báo "giảm 20 lần" trong khi chi phí thật cho mỗi vấn đề được giải quyết tăng gấp 4. Đơn vị đúng phải gắn với outcome: cost per resolved ticket, gồm mọi call, tool và escalation.

## Bài 2 · Visibility & attribution

Output lưu ở `showback.md`. Spend prod tổng $0.3237 (đã loại req-006 ở dev và req-011 ở staging).

1. Tenant tốn nhất là **acme: $0.1320 (40.8%)**, theo sau là lawfirm $0.1160 (35.8%) và startup_x $0.0487 (15.1%). Nhóm `(untagged)` theo tenant là $0.0270 (8.3%, req-012 không có tag tenant và `team_id` null). Khoảng cách acme với lawfirm là $0.016, nhỏ hơn phần untagged, nên nếu $0.027 đó thuộc về lawfirm thì thứ hạng đảo ngược. Vì vậy câu trả lời chỉ đáng tin sau khi kéo untagged về gần 0. Ngoài ra req-010 chỉ được gán cho lawfirm nhờ fallback `team_id`, không phải nhờ tag. Theo feature, `(untagged)` là $0.018 (5.6%, req-008) và tỉ lệ spend prod thiếu tag bắt buộc là **5.8%** (req-007 thiếu `user_id`, req-008 thiếu `feature`).
2. Gateway tự điền những gì nó biết chắc và chỉ chặn khi không suy ra được: lấy `model` từ request, `user_id` và `tenant` từ API key/virtual key (mỗi key gắn với một team/tenant, giống `team_id` của LiteLLM), `env` từ key hoặc endpoint. `feature` bắt buộc client gửi; mỗi service có một default feature gắn vào key của nó. Request thiếu tag ở prod trả lỗi 400 rõ ràng (như `finops_trace_tagging.py`), còn dev/staging chỉ cảnh báo. Triển khai theo hai bước: chế độ log-only một tuần để đo request nào sẽ bị chặn, sửa client, rồi mới bật enforce. Như vậy không chặn nhầm request hợp lệ.
3. Bắt đầu bằng **showback**: dữ liệu mới có 5.8% spend thiếu tag và 8.3% spend không xác định được tenant, chưa đủ chính xác để tính tiền. Showback cho tenant thấy số liệu, tạo áp lực sửa tag mà không gây tranh chấp hoá đơn. Rủi ro: showback không có hậu quả tài chính nên team có thể phớt lờ, cost không giảm. Cần đặt mốc chuyển sang chargeback (ví dụ khi untagged < 2% trong 2 tháng liên tiếp) và có người chịu trách nhiệm cho mỗi dòng.

## Bài 3 · Routing & cascade theo Pareto

1. 
2. 
3. 
4. 

## Bài 4 · Prompt caching

1. 
2. 
3. 
4. (tuỳ chọn)

## Bài 5 · Semantic-cache trap

1. 
2. 
3. 
4. (tuỳ chọn)

## Bài 6 · Log sampling

1. 
2. 
3. 
4. 

## Bài 7 · Cut-validation gate

1. 
2. 
3. 
4. 
