# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Văn Hậu
Mã sinh viên: 2A202603932

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Per call, cấu hình B (Haiku: `$0.0005`/call) rẻ hơn cấu hình A (Sonnet: `$0.0100`/call) **20 lần**. Nhưng tính trên mỗi ticket giải quyết được, B (`$0.6486`/resolved ticket) lại **đắt hơn 3.93 lần** so với A (`$0.1652`/resolved ticket). Phần lớn chi phí của B nằm ở **human escalation cost** (`$45.00` trên tổng `$45.40`, chiếm **99.1%**; chi phí model và tool chỉ chiếm `$0.20` mỗi loại, tức 0.4%).
2. Hai cấu hình có cost per resolved ticket bằng nhau tại mức `human_cost_usd ≈ $0.0851`/ticket (`(0.03478 - 0.00571) / (30/70 - 8/92)`). Khi chi phí escalate vượt `$0.0851`, B bắt đầu đắt hơn A.
3. Đo theo "requests served" hay "per token" bỏ qua tỷ lệ giải quyết thành công (resolution rate), số vòng gọi lặp lại (retries/loops) và chi phí xử lý lỗi/escalate sang người; một model rẻ per token nhưng giải quyết kém có thể làm tổng chi phí thực tế tăng vọt.

## Bài 2 · Visibility & attribution

1. Theo bảng showback `prod`, tenant tốn nhất tháng này là **`acme`** với `$0.1320` (**40.8%**), tiếp theo là `lawfirm` (`$0.1160`, 35.8%) và `startup_x` (`$0.0487`, 15.1%). Tuy nhiên có `$0.0270` (**8.3%**) nằm trong nhóm `(untagged)` và **5.8%** tổng spend prod bị thiếu tag bắt buộc (`req-007` thiếu `user_id`, `req-008` thiếu `feature`), nên số liệu phân bổ cho các tenant vẫn chưa hoàn toàn chính xác nếu chi phí untagged tập trung vào một tenant nào đó.
2. Ở gateway, tự động ánh xạ `tenant`/`team_id` và `user_id` từ API key / JWT token đã xác thực, chỉ yêu cầu client truyền header `feature` (và `env`) cho traffic `prod` (trả `400 Bad Request` nếu thiếu `feature`), còn môi trường `dev`/`staging` cho phép gắn giá trị mặc định để không chặn nhầm request hợp lệ.
3. Nên bắt đầu bằng **showback** vì vẫn còn `8.3%` spend `(untagged)` và `5.8%` thiếu tag bắt buộc; cần minh bạch hóa và chuẩn hóa tagging trước khi tính tiền thật. Rủi ro của showback là không tạo áp lực tài chính trực tiếp nên các đội có thể chậm khắc phục lỗi gắn tag hoặc chậm tối ưu chi phí.

## Bài 3 · Routing & cascade theo Pareto

1. Với eval gate `90%`, ngưỡng được chọn là **`0.6`** (resolution rate `90.5%`, escalation rate `17.4%`, cost per resolved `$0.00199`). So với baseline gọi thẳng Sonnet (`$0.00819`/resolved, resolution `98.3%`), ngưỡng này tiết kiệm **75.6%** cost per resolved ticket.
2. Khi `human_cost_usd = 1.5`, ngưỡng tối ưu chuyển lên **`1.0`** (escalate 100%, resolution `98.3%`, `$0.03454`/resolved; trong khi ở ngưỡng `0.6` chi phí vọt lên `$0.15945`/resolved). Vì chi phí người xử lý `$1.50` lớn hơn rất nhiều lần chi phí gọi Sonnet, việc để Haiku trả lời sai dù chỉ thêm vài phần trăm ticket cũng làm tổng cost per resolved tăng mạnh.
3. Ở ngưỡng **`1.0`**, cascade đắt hơn gọi thẳng Sonnet (`$0.00860`/resolved vs `$0.00819`/resolved khi `human_cost=0`; `$0.03454` vs `$0.03413` khi `human_cost=1.5`). Do `escalation_rate = 100%`, mọi ticket đều trả tiền cho cả lần gọi Haiku lẫn lần gọi Sonnet mà resolution rate không vượt quá Sonnet-only.
4. Trước khi đưa vào production, cần kiểm tra trên tập eval thực tế (phân bố câu hỏi thật), đánh giá độ hiệu chuẩn của confidence score (confidence calibration), đo p95 latency/TTFT khi bị gọi 2 lần, và chạy shadow/canary rollout để theo dõi drift.

## Bài 4 · Prompt caching

1. Trên Sonnet 5.5, hit rate hoà vốn với TTL 5 phút là **20.8%**, với TTL 1 giờ là **51.3%**. Chỉ nên trả thêm write premium (`2.0x`) cho TTL 1 giờ khi traffic lặp lại cùng prefix cách nhau lâu hơn 5 phút nhưng trong vòng 1 giờ và đạt hit rate thực tế vượt `51.3%`.
2. Trên 10 request mẫu, layout "prefix ổn định trước" đạt `9 hit / 1 miss` (90% hit), còn "order ID lên đầu" chỉ đạt `2 hit / 8 miss` (20% hit, chỉ hit khi trùng `order_id` đã gọi). Vì prefix cache khớp tuần tự từ đầu prompt, đặt `order_id` biến thiên lên đầu làm mất khớp toàn bộ 8,000 token ổn định phía sau; mọi đơn hàng mới đều miss nhưng vẫn phải ghi cache mới và chịu write premium (`1.25x`), khiến chi phí cao hơn cả không bật cache.
3. Khi cache hit `80%`, request tốn `$0.01004` (giảm từ `$0.02140`), trong đó chi phí output (`$0.00500`) chiếm **49.8%** tổng chi phí request. Đòn bẩy tiếp theo là rút gọn output token (concise prompt, structured JSON, giới hạn `max_tokens`) hoặc route/cascade các tác vụ đơn giản sang model rẻ hơn.
4. (tuỳ chọn) Chưa thực hiện thí nghiệm trên `llama.cpp` trong phiên làm việc offline này.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng `0.85` (ngưỡng trong `semantic_cache.py`), có `8 hits` nhưng tới `7 false hits` — **false-hit rate là 88%** (`7/8`). Một false hit trả nhầm thông tin đơn hàng, số điện thoại, trạng thái hoàn tiền hoặc mã khuyến mãi của người/đơn khác, gây lộ thông tin hoặc tư vấn sai cho khách hàng.
2. Tăng ngưỡng lên `0.95` đưa cả `false hits` lẫn `hits` về `0` (cache hit rate = `0%`). Nó không giải quyết được cấu trúc near-miss mà lại chặn luôn toàn bộ các cặp paraphrase hợp lệ (điểm cao nhất chỉ đạt `0.924`), làm mất hoàn toàn lợi ích tiết kiệm của semantic cache.
3. Entity guard theo chữ số sẽ bỏ sót các khác biệt về từ phủ định/khẳng định ("có" vs "không", "được" vs "chưa"), ngày tháng hoặc số lượng viết bằng chữ ("chủ nhật" vs "thứ hai"), tên sản phẩm/địa danh không chứa số, hoặc thay đổi đối tượng/ngữ cảnh câu hỏi.
4. (tuỳ chọn) Đã đo trực tiếp với embedding thật (`gemini-embedding-001`): các cặp paraphrase tăng điểm mạnh lên **`0.9296–0.9955`** (so với `0.509–0.924` ở trigram offline), nhưng các cặp near-miss cũng đạt **`0.8595–0.9500`** (ví dụ `Hủy đơn #55501` vs `#55510` đạt `0.9500`). Ở ngưỡng `0.85`, **cả 16/16 cặp đều hit** (`8 true hits`, `8 false hits` — false-hit rate **50.0%**); ở `0.90` vẫn còn `5 false hits` (`38.5%`). Như vậy bẫy near-miss **không hề biến mất mà nặng hơn về số ca dính bẫy** (8/8 cặp near-miss đều vượt ngưỡng `0.85` thay vì 7/8 như trigram). Chỉ khi kết hợp **`entity_guard`** ở ngưỡng `0.85` thì mới đạt tối ưu: **`8/8` true hits, `0` false hits (0.0%)**.

## Bài 6 · Log sampling

1. Trên `50,000` log của `5,000` trace, policy giữ lại `8,538` log, tương ứng mức giảm **5.9x** (giữ đủ `98/98` log `ERROR`, giảm chi phí 1M log/ngày 4 KB từ `$2.10/ngày` xuống `$0.36/ngày`). Mức này thấp hơn `10–100×` vì tỉ lệ trace phải giữ 100% trong tập giả lập khá cao (khoảng 11% tổng số trace có WARN/ERROR/chậm >10s/cost >$1) và các trace bình thường vẫn giữ `10%` log `INFO` (chiếm 60% số log mỗi trace).
2. Dùng chung `bucket(trace_id)` để giữ hoặc bỏ **trọn vẹn cả trace** một cách nhất quán; nếu tung đồng xu riêng từng log thì một trace lỗi/chậm được giữ lại hoặc trace cần debug sẽ bị khuyết các bước trung gian trong vòng lặp agent.
3. Head sampling chỉ quyết định ở thời điểm bắt đầu request khi chưa biết tổng latency hay tổng chi phí, nên sẽ bỏ sót phần lớn (90%–99%) các trace khởi đầu bình thường nhưng về sau bị kẹt loop/tool chậm hơn `10s` hoặc phát sinh chi phí vượt `$1`.
4. Dành một tỷ lệ nhỏ (`1%`) bucket để giữ trọn vẹn `INFO + DEBUG` cho nhóm trace bình thường làm mẫu chuẩn, đồng thời hạ tỷ lệ giữ `INFO` đại trà (ví dụ xuống `2–5%`) hoặc chuyển sang đếm metrics/aggregation để tổng ngân sách log không tăng.

## Bài 7 · Cut-validation gate

1. Ứng viên rẻ nhất là **`100% Haiku 5.5`** (`cut_haiku_only.json`, giảm **94%** cost per resolved). Tuy nhiên nó bị loại vì **FAIL** cả hai kiểm tra chất lượng: `eval_below_min` (`0.818 < 0.900`) và `eval_regression` (giảm `0.102 > 0.020`).
2. `cut_scale_to_zero.json` giữ nguyên `eval_score = 0.920` nhưng FAIL `latency_p95` (`9400 ms > 4000 ms`) và `ttft_p95` (`8900 ms > 800 ms`) do cold start ban đêm. Giải pháp là giữ tối thiểu một warm instance (hoặc pre-warm theo lịch trước khung giờ có request) kết hợp fallback/route các request đầu tiên khi đang wake-up sang cloud API hoặc cascade để giữ p95 TTFT dưới `800 ms`.
3. Ứng viên đặt order ID lên đầu (`cut_prefix_order_id_first.json`) làm cost tăng **+11%** nên bị chặn bởi `no_savings`. Gate phải fail vì mọi thay đổi tối ưu chi phí chỉ đáng đưa lên production khi thực sự giảm cost per resolved; nếu không tiết kiệm được chi phí mà vẫn tăng độ phức tạp và rủi ro thì phải chặn lại.
4. Gắn script vào **CI/CD** (chạy tự động trên mọi PR chỉnh prompt, model, ngưỡng router/cache hoặc cấu hình serving) và bước kiểm tra trước khi promote cấu hình lên production. Chỉ tech lead/service owner phối hợp với FinOps/SRE mới có quyền override trong trường hợp khẩn cấp và phải có ticket ghi rõ lý do cùng thời hạn khắc phục.
