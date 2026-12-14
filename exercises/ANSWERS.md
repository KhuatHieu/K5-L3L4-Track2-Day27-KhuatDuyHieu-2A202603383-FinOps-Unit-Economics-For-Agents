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

Kết quả quét lưu ở `pareto.csv`. Baseline 100% Sonnet: resolution 98.3%, $0.00819/resolved.

1. Với gate 90%, ngưỡng được chọn là **0.6**: escalate 17.4%, resolution 90.5%, **$0.00199/resolved**. So với gọi thẳng Sonnet là tiết kiệm **≈75.6%** cost per resolved ticket ($0.00199 so với $0.00819). Đổi lại resolution giảm từ 98.3% xuống 90.5%, tức thêm ~78 ticket trên 1.000 không được giải quyết. Đó là lý do câu 2 quan trọng.
2. Với `human_cost_usd=1.5`, ngưỡng tối ưu nhảy lên **1.0** ($0.03454/resolved) và đường Pareto chỉ còn đúng một điểm này. Ngưỡng 0.6 lúc này tốn $0.15945/resolved, đắt gấp 4.6 lần. Lý do: mỗi ticket không giải quyết được tốn $1.50, gấp ~500 lần một call Sonnet (~$0.003), nên mỗi điểm phần trăm resolution đáng giá hơn mọi khoản tiết kiệm token. Hơn nữa, ngay cả ngưỡng 1.0 vẫn đắt hơn gọi thẳng Sonnet ($0.03413), vì vậy khi escalation đắt, cấu hình đúng là **bỏ cascade, gọi thẳng Sonnet**.
3. Ở ngưỡng **1.0** (human cost = 0): mọi ticket đều escalate, nên mỗi ticket trả Haiku **và** Sonnet. Cost $0.00860/resolved so với $0.00819 của Sonnet-only (đắt hơn ~5%) mà resolution bằng nhau (98.3%), vì câu trả lời cuối luôn đến từ Sonnet. Call Haiku thành chi phí chìm không mang lại gì. Tổng quát, cascade chỉ có lời khi tỉ lệ ticket Haiku tự xử lý đủ lớn để bù cost Haiku trả thêm cho những ticket bị escalate. Ở ngưỡng 0.9 (escalate 70.7%) vẫn rẻ hơn ($0.00620), nhưng nếu ngưỡng tiến gần 1.0 lợi thế biến mất.
4. Trước khi lên production cần kiểm: (a) tập eval lấy từ traffic thật, đủ lớn, phân tầng theo loại ticket/tenant/ngôn ngữ, có khoảng tin cậy cho resolution 90.5% (sát gate 90%, dễ trượt); (b) confidence của Haiku có được calibrate trên dữ liệu thật hay không (bộ giả lập giả định confidence tách rõ ticket dễ và khó); (c) định nghĩa "resolved" thống nhất với nghiệp vụ, đo cả CSAT/tỉ lệ ticket mở lại chứ không chỉ đúng/sai; (d) latency p95 của nhánh escalate (hai call nối tiếp) có còn trong SLO; (e) chi phí human escalation thật, vì câu 2 cho thấy nó đảo ngược quyết định; (f) shadow/canary một phần traffic và theo dõi drift sau khi ship.

## Bài 4 · Prompt caching

Output: không cache $0.02140/req (≈$64,200/tháng ở 100k req/ngày); cache hit 80% $0.01004/req (≈$30,120/tháng, giảm 53%). Mô phỏng 10 request: prefix ổn định trước 9 hit / 1 miss, order ID lên đầu 2 hit / 8 miss.

1. Với Sonnet, hit rate hoà vốn là **20.8%** với TTL 5 phút (h = 0.25/1.20) và **51.3%** với TTL 1 giờ (h = 1/1.95). TTL 1h có write premium 2x (so với 1.25x) nên cần hit rate cao hơn nhiều mới có lời. Chỉ nên trả thêm cho TTL 1h khi traffic thưa hơn 5 phút giữa hai request cùng prefix (ban đêm, tenant nhỏ, batch job chạy theo giờ, agent loop có tool call chạy lâu): khi đó TTL 5m gần như toàn miss và trả write 1.25x liên tục, còn TTL 1h vẫn giữ được hit rate trên 51%. Nếu traffic dày (request cách nhau dưới 5 phút) thì TTL 5m tự được làm mới và rẻ hơn: ở hit 90% là $0.00812 so với $0.00932 của 1h.
2. Prefix cache khớp theo từng token từ đầu prompt. Khi order ID (khác nhau mỗi đơn) đứng đầu, prefix của mỗi request khác nhau ngay từ segment đầu tiên (`shared_prefix_tokens` = 0), nên khoá cache gần như không bao giờ lặp lại. Chỉ hit khi cùng một đơn hỏi lại (2/10 trong mô phỏng). Nhưng breakpoint vẫn đặt sau 8,020 token nên mỗi miss vẫn **ghi** cả prefix với hệ số 1.25x. Kết quả ở hit 20%: $0.02156/req, **đắt hơn không cache** ($0.02140), dưới ngưỡng hoà vốn 20.8%. Đó là ứng viên `cut_prefix_order_id_first` ở bài 7.
3. Ở hit 80%, input chỉ còn ≈$0.00504/req, còn output 500 token × $10/MTok = $0.005, tức **output ≈ 50%** cost request (trước khi cache chỉ ~23%). Cache không giảm được output, nên đòn bẩy tiếp theo là: giới hạn độ dài output (`max_tokens`, yêu cầu trả lời ngắn, structured output), cắt reasoning token không cần thiết, route câu dễ sang model rẻ hơn (cascade bài 3), dùng Batch API (-50%) cho việc không cần realtime, và semantic cache để bỏ hẳn call cho câu lặp lại (nhưng cẩn thận bẫy ở bài 5).
4. (tuỳ chọn) Chưa thực hiện: thí nghiệm cần chạy llama.cpp local, ngoài phạm vi phần offline của bài tập.

## Bài 5 · Semantic-cache trap

Kết quả với embedding trigram offline, 16 cặp:

| Ngưỡng | Hits | False hits | False-hit rate | Có entity guard |
|---:|---:|---:|---:|---|
| 0.80 | 11 | 8 | 73% | 3 hits, 0 false |
| 0.85 | 8 | 7 | 88% | 1 hit, 0 false |
| 0.90 | 7 | 6 | 86% | 1 hit, 0 false |
| 0.95 | 0 | 0 | 0% | 0 hits |

1. Ở ngưỡng 0.85, false-hit rate là **88%** (7/8 hit là sai). Chỉ 1 hit đúng ("giao hàng vào chủ nhật"), còn 7 near-miss khác một chữ số trong mã đơn, số điện thoại hoặc mã giảm giá (similarity 0.89–0.93) đều bị trả nhầm câu trả lời cache. Hậu quả: khách nhận trạng thái giao hàng, hoàn tiền, phí ship của **đơn người khác**; hủy hay đổi địa chỉ nhầm đơn; được báo mã SALE20 còn hạn dựa trên SALE50. Đây vừa là lỗi nghiệp vụ, vừa là rò rỉ dữ liệu cá nhân (số điện thoại → danh sách đơn của người khác), và khách không có cách nào phát hiện vì câu trả lời trông hoàn toàn hợp lý.
2. Ở 0.95 false hit về 0 nhưng **hit cũng về 0**: cache không còn tác dụng, chỉ thêm latency và chi phí embedding. Near-miss lại có similarity *cao hơn* phần lớn paraphrase thật (SALE50/SALE20 là 0.930, còn "đổi trả hàng lỗi" chỉ 0.509), nên không có ngưỡng nào tách được hai nhóm. Similarity đo độ giống bề mặt, không đo "câu trả lời có còn đúng". Ngưỡng là một trục sai để sửa lỗi này; cần thêm điều kiện về nội dung (entity guard), hoặc chỉ cache những câu không phụ thuộc vào entity.
3. Guard chỉ nhìn từ có chữ số, nên bỏ sót: **phủ định / đảo nghĩa** ("có được đổi trả" và "không được đổi trả", "đã giao" và "chưa giao"); **ngày giờ, số lượng viết bằng chữ** ("thứ hai" và "thứ ba", "hai món" và "ba món", "tháng sau"); **entity không có chữ số** (tên sản phẩm, thành phố, hạng thành viên "Vàng" và "Bạc", email); **ngữ cảnh người dùng** (cùng câu "đơn của tôi ở đâu?" nhưng hai khách khác nhau, cần đưa user_id/tenant vào khoá cache); và **thời gian** (câu trả lời đúng hôm qua đã cũ, như tồn kho, khuyến mãi). Ngược lại, guard cũng chặn nhầm khi cùng entity viết khác ("#48213" và "48 213").
4. (tuỳ chọn) Chưa đo được vì máy không có `GEMINI_API_KEY`. Dự đoán: embedding thật đẩy paraphrase lên cao (ví dụ 0.509 có thể lên >0.9), nhưng near-miss chỉ khác 1–2 chữ số thì gần như giống hệt về ngữ nghĩa nên vẫn ~0.95+. Hai nhóm vẫn chồng lên nhau, và vì hit rate tổng tăng, đội dễ tin cache "hoạt động tốt" rồi hạ ngưỡng; **bẫy nặng thêm** vì khó thấy hơn. Entity guard vẫn cần thiết.

## Bài 6 · Log sampling

Output: 50,000 log → giữ 8,538 (**giảm 5.9x**); ERROR giữ được 98/98; ở 1M log/ngày, 4 KB/log, cost log giảm từ $2.10/ngày xuống $0.36/ngày.

1. Giảm **5.9 lần**, thấp hơn mức 10–100x trên slide vì tập giả lập có tỉ lệ trace "bất thường" rất cao: 567/5,000 trace (11.3%) phải giữ 100% (272 có WARN, 98 có ERROR, 176 chậm hơn 10s, 45 cost > $1, có trùng nhau). Riêng nhóm này đóng góp 5,670 log, tức **66% số log giữ lại**. Nhóm trace bình thường (44,330 log) chỉ giữ 2,868 (~6.5%, tương đương giảm ~15x). Thêm vào đó mỗi trace chỉ có 10 log với 60% là INFO (giữ 10%), không có nhiều DEBUG chi tiết. Ở production, tỉ lệ lỗi thường dưới 1% và agent loop sinh hàng trăm log DEBUG mỗi trace, nên mức giảm mới chạm 10–100x. Mức giảm phụ thuộc trực tiếp vào tỉ lệ trace phải giữ.
2. Để giữ hoặc bỏ **cả trace một cách nhất quán**. Một trace agent chỉ có ích khi đọc liền mạch: bước lập kế hoạch → tool call → kết quả → câu trả lời. Tung đồng xu riêng cho từng log sẽ giữ ngẫu nhiên vài bước rời rạc của rất nhiều trace, không trace nào đọc được trọn vẹn. Với `bucket(trace_id)` dùng chung, các rate lồng nhau: trace có bucket < 0.01 giữ cả INFO lẫn DEBUG, trace < 0.10 giữ đủ INFO. Hàm này còn deterministic, nên các service khác nhau (gateway, agent, tool) tự quyết định giống nhau mà không cần trao đổi, và chạy lại cho kết quả như cũ.
3. Head sampling quyết định ngay khi trace **bắt đầu**, lúc chưa biết trace sẽ chậm, tốn kém hay lỗi. Với tỉ lệ 10%, nó sẽ bỏ ~90% trong số 176 trace chậm và 45 trace cost > $1, đúng những trace cần nhất để debug latency (vòng lặp tool, retry, cold start) và cost (agent loop chạy mất kiểm soát, context phình to). Lỗi xảy ra ở bước sau cũng mất ngữ cảnh của các bước trước. Tail sampling buffer cả trace rồi mới quyết định khi đã biết latency, cost và level cao nhất.
4. Giữ ngân sách bằng cách tách "pattern" khỏi "log đầy đủ": (a) thêm một bucket nhỏ cố định (ví dụ 0.5–1% trace bình thường) giữ **trọn vẹn** mọi log, đủ để xem pattern mà chỉ tăng ~1% volume; (b) với phần còn lại, chuyển log thành **metric/aggregate** (số bước, số tool call, token, latency từng bước theo feature) rẻ hơn index từng event nhiều; (c) bật sampling cao tạm thời có thời hạn cho một tenant/feature/trace_id cụ thể khi đang điều tra; (d) đưa log mẫu vào tier rẻ (archive/ingest-only, không index, Datadog Flex Logs hoặc S3) và chỉ rehydrate khi cần. Theo dõi cost log hằng ngày so với ngân sách và tự hạ rate khi vượt.

## Bài 7 · Cut-validation gate

Kết quả chạy 4 ứng viên lưu ở `gate_results.txt` (SLO: eval ≥ 0.90, giảm ≤ 0.02, p95 latency ≤ 4000 ms, p95 TTFT ≤ 800 ms):

| Ứng viên | Eval | p95 latency | p95 TTFT | Cost | Kết quả |
|---|---:|---:|---:|---:|---|
| Cascade ngưỡng 0.6 | 0.905 | 3900 ms | 700 ms | −76% | **PASS** (exit 0) |
| 100% Haiku | 0.818 | 1900 ms | 300 ms | −94% | FAIL: `eval_below_min`, `eval_regression` |
| Cache, order ID lên đầu | 0.920 | 3350 ms | 560 ms | +11% | FAIL: `no_savings` |
| Scale-to-zero ban đêm | 0.920 | 9400 ms | 8900 ms | −17% | FAIL: `latency_p95`, `ttft_p95` |

1. Rẻ nhất là **100% Haiku** ($0.00049/resolved, giảm 94%). Nó bị loại vì eval score 0.818 thấp hơn ngưỡng tối thiểu 0.90 và giảm 0.102 so với baseline (giới hạn cho phép 0.02). Cứ 1.000 ticket thì thêm ~100 ticket không được giải quyết; như bài 1 và bài 3 cho thấy, chi phí escalation sang người sẽ nuốt hết khoản tiết kiệm token. Ứng viên qua gate là cascade 0.6, nhưng nó **sát mọi ngưỡng** (eval 0.905/0.90, giảm 0.015/0.02, latency 3900/4000 ms, TTFT 700/800 ms), nên cần canary và theo dõi kỹ sau khi ship.
2. Fail do cold start: 2/20 request (10%) ban đêm đi vào lúc instance đang ở 0, TTFT ~9 s. Cách giữ phần lớn tiết kiệm: **giữ một replica ấm tối thiểu (min replicas = 1) thay vì về 0**, chỉ scale các replica còn lại về 0. Chi phí một replica nhỏ ban đêm thấp hơn nhiều so với cả cụm. Kết hợp thêm: (a) **fallback sang API provider** (Sonnet) khi không có instance sẵn, request ban đêm được phục vụ ngay trong lúc pod khởi động; (b) pre-warm theo lịch trước giờ có traffic và giảm thời gian load model (image có sẵn weight, snapshot/lazy loading). Sau đó chạy lại gate để kiểm p95 TTFT ≤ 800 ms.
3. Mục đích của lần cắt là giảm cost, nên một thay đổi không giảm cost chỉ mang lại rủi ro và độ phức tạp, không có lợi ích. Ở đây cache được bật nhưng thứ tự prefix sai (bài 4), nên hit rate gần 0 mà vẫn trả write premium 1.25x: cost per resolved **tăng 11%** ($0.0091 so với $0.00819). Eval và latency không đổi nên nếu gate chỉ kiểm chất lượng thì thay đổi này đi qua và âm thầm đốt thêm tiền. Gate phải kiểm cả chiều cost để bắt những "tối ưu" phản tác dụng, và dùng `>=` để thay đổi không tạo ra tiết kiệm cũng không được ship với danh nghĩa cắt cost.
4. Gắn ở hai chỗ: (a) **CI trên mọi PR đổi cấu hình** ảnh hưởng cost (router/ngưỡng cascade, model, prompt template và thứ tự prefix, cấu hình cache, autoscaling), chạy eval offline trên tập chuẩn rồi gọi `gate.py`, exit code 1 chặn merge; (b) **trước khi promote canary lên 100%**, chạy lại gate trên số liệu canary thật (latency, TTFT, cost từ trace đã tag ở bài 2) và tự rollback nếu FAIL. Quyền override thuộc về người chịu trách nhiệm SLO (product/service owner cùng on-call lead), không phải người viết thay đổi. Override phải ghi lý do và thời hạn, có ticket theo dõi, và được ghi log để FinOps/eng review hằng tuần. Riêng `eval_below_min` không nên cho override vì đó là chất lượng phục vụ khách hàng.
