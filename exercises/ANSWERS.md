# Bài làm Ngày 27 · FinOps

Họ tên: Võ Lê Hải Đăng
Mã sinh viên: 2A202603577

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Một request RAG trên Sonnet 5.5 (8,200 input + 500 output, không cache) tốn **$0.0214**.
2. Dù Haiku rẻ hơn Sonnet 20 lần trên mỗi call ($0.0005/call so với $0.0100/call), **Sonnet lại rẻ hơn gần 4 lần tính trên mỗi ticket giải quyết được**: **$0.1652/resolved ticket** so với **$0.6486/resolved ticket** của Haiku.
3. Lý do là tỷ lệ giải quyết của Haiku thấp hơn (70% so với 92% của Sonnet), dẫn đến 30% ticket bị escalate sang người với chi phí $1.50/lần, làm đội tổng chi phí trung bình trên mỗi ticket thành công.

## Bài 2 · Visibility & attribution

1. Có 2 request prod thiếu tag bắt buộc là `req-007` (thiếu `user_id`) và `req-008` (thiếu `feature`), chiếm **5.8%** tổng spend prod.
2. Trong môi trường prod (tổng $0.3237):
   - Theo **tenant**: `acme` chiếm nhiều nhất ($0.1320, 40.8%), tiếp theo là `lawfirm` ($0.1160, 35.8%), `startup_x` ($0.0487, 15.1%), và `(untagged)` ($0.0270, 8.3%).
   - Theo **feature**: `summary` ($0.1290, 39.8%) và `contract_review` ($0.1160, 35.8%) chiếm phần lớn, tiếp theo là `support_chat` ($0.0570, 17.6%), `(untagged)` ($0.0180, 5.6%), và `faq_bot` ($0.0037, 1.2%).
3. Việc thiếu tag làm xuất hiện nhóm `(untagged)` (5.6%–8.3% chi phí), khiến không thể quy trách nhiệm (showback/chargeback) chính xác cho từng team hay tính năng.

## Bài 3 · Routing & cascade theo Pareto

1. Baseline 100% Sonnet đạt resolution rate **98.3%** với chi phí **$0.00819/resolved**.
2. Khi quét ngưỡng confidence từ 0.0 đến 1.0, ngưỡng **0.6** là điểm rẻ nhất vẫn qua được eval gate (>= 90%):
   - Escalation rate: **17.4%**
   - Resolution rate: **90.5%** (PASS gate)
   - Cost per resolved: **$0.00199** (giảm ~75.7% so với baseline 100% Sonnet).
3. Nếu đặt ngưỡng thấp hơn (0.0–0.5), chi phí giảm thêm nhưng resolution rate rớt xuống dưới 90% (FAIL gate).
4. Ngưỡng 0.6 là lựa chọn tối ưu trên đường Pareto để cân bằng giữa chất lượng và chi phí.

## Bài 4 · Prompt caching

1. Với Sonnet (8,000 prefix + 200 suffix + 500 output, 100k req/ngày): không cache tốn **$0.02140/req** ($64,200/tháng); bật cache với hit rate 80% giảm còn **$0.01004/req** ($30,120/tháng), tiết kiệm hơn một nửa.
2. Hit rate hòa vốn cho Sonnet là **20.8%** với TTL 5 phút và **51.3%** với TTL 1 giờ. Nếu traffic thấp không đạt mức hit rate này, bật cache sẽ lỗ hơn không dùng cache vì phải trả phí cache write cao hơn.
3. Thứ tự prefix quyết định hiệu quả cache: đặt phần ổn định (`system`, `policy`, `tools`) lên trước cho **9 hit / 1 miss**, trong khi đặt `order_id` lên đầu làm gãy prefix từ đầu nên chỉ còn **2 hit / 8 miss**.

## Bài 5 · Semantic-cache trap

1. Nếu chỉ dựa vào độ tương đồng ngữ nghĩa (cosine similarity), các câu near-miss (chỉ khác mã đơn, số điện thoại, mã giảm giá) vẫn đạt similarity rất cao (0.826–0.930), dẫn đến **false-hit rate lên tới 73%–88%** ở ngưỡng 0.80–0.90 (ví dụ ngưỡng 0.85 có 8 hits thì hết 7 hits trả sai đáp án).
2. Khi thêm `entity_guard` (yêu cầu khớp chính xác các entity chứa số), **false hits giảm về 0** ở mọi ngưỡng (ví dụ ngưỡng 0.80 giữ được 3 true hits và 0 false hits).
3. Bài học: semantic cache không thể dùng đơn thuần cho các câu hỏi chứa định danh/tham số cụ thể mà bắt buộc phải có bước kiểm tra entity hoặc tách template.

## Bài 6 · Log sampling

1. Áp dụng policy sampling trên 50,000 log (5,000 trace): chỉ giữ lại **8,538 log**, giảm volume **5.9x**.
2. Toàn bộ **98/98 log ERROR** (cùng các trace WARN, chậm > 10s, hoặc cost > $1) đều được giữ lại 100%, không bị mất dữ liệu debug quan trọng.
3. Với 1M log/ngày (4 KB/log), chi phí log giảm từ **$2.10/ngày** xuống còn **$0.36/ngày** sau khi sampling.

## Bài 7 · Cut-validation gate

1. `cut_cascade_th06.json` (**PASS**): eval 0.905 (baseline 0.920), p95 latency 3900 ms, p95 TTFT 700 ms, giảm **76%** chi phí — đáp ứng đủ mọi SLO và tiết kiệm rõ rệt.
2. `cut_haiku_only.json` (**FAIL**): giảm 94% chi phí nhưng eval tụt xuống 0.818 (`eval_below_min`, `eval_regression`).
3. `cut_scale_to_zero.json` (**FAIL**): giảm 17% chi phí nhưng p95 latency lên 9400 ms và p95 TTFT lên 8900 ms (`latency_p95`, `ttft_p95`).
4. `cut_prefix_order_id_first.json` (**FAIL**): đặt `order_id` lên đầu làm miss cache liên tục, chi phí tăng **+11%** thay vì giảm (`no_savings`).
