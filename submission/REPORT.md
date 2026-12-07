# Báo cáo Lab 21: Tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Võ Huy Hoàng · MSSV: 2A202603397 · Mã học viên (`--team`): 2A202603397

Máy đo: CPU Intel Core i9-12900H (14 lõi, 20 luồng), RAM 24 GB, Windows 11 Pro, dùng `compose.yaml` với mỗi engine được ghim 4 CPU và giới hạn 3 GB RAM.

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3-5 trang, memo Phần E tối đa 1 trang.

## Phần A: Ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng và gateway | 20 | Truyền request/response, xác thực |
| Đọc feature và tạo vector | 15 | Lấy feature trước giao dịch |
| Tra vector | 25 | SLO p99 của thành phần theo đề bài |
| Rule engine và model | 20 | Tổng hợp điểm, ra quyết định |
| Log và phản hồi nội bộ | 10 | Ghi nhận quyết định |
| Dự phòng | 10 | Dao động tải và các việc phát sinh |

Lý do đặt SLO trên p99 thay vì trung bình: tổng ngân sách chỉ có 100 ms, mà giá trị trung bình rất dễ che lấp các giao dịch bị chậm đột biến ở phần đuôi. Dùng p99 giúp kiểm soát nhóm giao dịch chậm này. Ngoài ra, cộng tổng p99 của từng bước không đồng nghĩa với p99 toàn luồng vì độ trễ giữa các bước có thể tương quan với nhau, nên vẫn cần đo end-to-end thực tế.

**A2.** Chạy exact kNN trên tập 70.119 dòng PaySim (10 feature, 1 client) cho kết quả `p50 = 9,093 ms` và `p99 = 21,482 ms` (`results/fraud.csv`, `index=none`, 15:48:19). Mức này vẫn nằm dưới ngưỡng 25 ms trong điều kiện đo đơn giản, nhưng chưa nói lên được liệu nó có giữ vững khi tải cao hoặc có ghi đồng thời hay không. Nếu ngoại suy tuyến tính thô tới ngưỡng 25 ms thì được khoảng `70.119 × 25 / 21,482 ≈ 81.602` dòng. Đây mới là ước lượng thô để tham khảo, chứ chưa phải ngưỡng bắt buộc phải chuyển sang ANN vì thực tế còn phụ thuộc vào cache, I/O, xử lý song song và các chi phí cố định khác.

**A3.** Phần này chỉ xét các lượt ramp không lỗi từ 16:14:49 đến 16:16:08 (`results/ramp.csv`; hình `results/ramp.png`). Khi tăng từ 4 lên 8 client, QPS tăng từ `2.093,2` lên `3.388,6`. Nhưng từ 8 lên 16 client, QPS chỉ nhích thêm khoảng 3,1% lên `3.493,8`, trong khi độ trễ trung bình tăng từ `2,36 ms` lên `4,58 ms`. Như vậy vùng bão hoà (knee) nằm quanh mốc 8 client, lúc này server đã ăn gần hết 4 CPU được cấp (`3,75–3,95` lõi). Lên tới 32 client thì p99 là `16,71 ms`, còn 64 client vọt lên `35,44 ms` và vượt ngân sách. Kiểm tra nhanh theo định luật Little tại 16 client: `3.493,8 × 4,58 / 1.000 ≈ 16,00`, khớp với số client đồng thời; các mức khác cũng cho kết quả tương tự.

Nếu mỗi giao dịch cần 1 lần tra vector, cận dưới theo throughput trước khi bão hoà là `ceil(2.000 / 3.388,6) = 1` replica. Tuy nhiên đây mới là ước lượng cho tải chỉ đọc; trước khi chốt số replica cho production vẫn phải kiểm tra tải open-loop ở mức 2.000 TPS và tính sẵn sàng (1 replica thì không có khả năng chịu lỗi). Lưu ý là 7 dòng đầu trong `ramp.csv` bị lỗi kết nối (QPS=0, NaN) vẫn được giữ nguyên làm bằng chứng; sau khi đặt `PGHOSTADDR=127.0.0.1` thì các lượt đo đều có `errors=0`.

## Phần B: Index và đánh đổi

**B1.** Bảng so sánh tại điểm tham số search nhỏ nhất đạt `recall >= 0,90` (8 client, chỉ đọc). Nguồn: `results/sweep.csv`, các dòng 16:18:33, 16:23:41, 16:25:24 và `results/pareto.png`.

| Engine (`--opt` mặc định, chuỗi rỗng) | Build (s) | Dung lượng (MB) | RAM container (MB) | Search | Recall | QPS |
|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | 47,7 | 371,1 index | 885,4 | ef_search=20 | 0,9002 | 4.813,9 |
| pg-vchordrq | 7,8 | 394,4 index | 877,4 | probes=10 | 0,9015 | 2.717,4 |
| qd-int8 | 4,0 | 402,0 collection | 604,0 | ef=32 | 0,9030 | 4.196,9 |

Trong các lượt này, VectorChord build nhanh hơn HNSW khoảng `47,7 / 7,8 = 6,12` lần, nhưng tại ngưỡng recall 0,90 thì QPS lại thấp hơn và dung lượng index lớn hơn 23,3 MB. Về cơ chế, IVF phải quét nhiều cụm hơn để kéo recall lên, còn RaBitQ giảm chi phí ước lượng khoảng cách nhưng vẫn cần bước xử lý/chấm lại ứng viên, nên không mặc nhiên nhỏ hơn mọi loại index khác.

Cũng cần lưu ý khi đọc bảng: dung lượng của Qdrant là tính cả collection chứ không riêng `index_mb` như Postgres; RAM là mức đo toàn container (gồm cả cache). Thời gian `build_s` của Qdrant chỉ đo đoạn chờ index sau khi upload, còn Postgres đo lệnh `CREATE INDEX`, nên không lấy tỷ số này để kết luận tổng thời gian triển khai. Bài này chưa đo `halfvec` hay `IVF-PQ`; về lý thuyết `halfvec` giảm một nửa số byte lưu vector so với `float32` và có thể giảm băng thông/cache miss, nhưng chưa có số đo thực tế trong bài.

**B2.** Với `qd-int8, ef=64` (8 client, cùng một index), 3 dòng đo lặp trong `sweep.csv` lúc 16:28:00, 16:28:15 và 16:28:30 cho QPS lần lượt là `3.735,9`, `3.588,9` và `3.611,9`, còn recall giữ nguyên `0,9518`. QPS trung bình đạt `3.645,57`, biên độ dao động `147,0` (chiếm `4,03%` trung bình), độ lệch chuẩn mẫu khoảng `79,07` QPS. Với mức dao động quanh 4% như vậy, một mẫu 3 lần đo chưa đủ để kết luận chênh lệch nhỏ giữa hai cấu hình là có ý nghĩa; muốn chắc chắn hơn cần đo lặp xen kẽ cả hai. Recall không đổi trên cùng một index cũng không đồng nghĩa với việc sẽ ổn định khi rebuild lại hoặc khi có churn (thêm/xoá).

**B3.** Số liệu đại diện lần chạy đầu trong `results/fraud.csv` (15:48:19 và 16:30:14–16:33:26). Cấu hình: HNSW `m16` dùng `ef_construction=64`; `m4` dùng `ef_construction=16`; IVFFlat dùng `lists=265`.

| Index / search | Recall | Fill | Catch@1% | AUC | p99 (ms) |
|---|---:|---:|---:|---:|---:|
| Exact | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 21,482 |
| HNSW m16 / ef=5 | 0,4740 | 0,5005 | 0,8467 | 0,9589 | 5,727 |
| HNSW m16 / ef=40 | 0,9678 | 1,0000 | 0,8783 | 0,9753 | 3,304 |
| HNSW m4 / ef=5 | 0,3885 | 0,5001 | 0,8210 | 0,9355 | 6,309 |
| HNSW m4 / ef=40 | 0,7277 | 1,0000 | 0,8440 | 0,9588 | 3,103 |
| IVFFlat / probes=1 | 0,8728 | 0,9994 | 0,8904 | 0,9775 | 2,347 |
| IVFFlat / probes=2 | 0,9784 | 1,0000 | 0,8922 | 0,9794 | 2,320 |
| IVFFlat / probes=32 | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 6,388 |

**B3a.** Khi `k=10` mà đặt `ef_search=5`, số ứng viên tìm được không đủ nên hệ thống chỉ trả về khoảng một nửa số lượng yêu cầu (`fill` trong CSV nhỉnh hơn `0,5` một chút chứ không phải lúc nào cũng chẵn 5 dòng). Hệ thống cũng không báo lỗi khi thiếu hàng xóm. Do đó, khi vận hành cần theo dõi thêm `returned_count/k`, tỷ lệ query bị thiếu `k` và các trường hợp trả về rỗng, bên cạnh các chỉ số quen thuộc như errors hay latency.

**B3b.** So với exact, ở lần chạy đầu `m16/ef5` rớt `52,60` điểm phần trăm recall nhưng `catch` chỉ giảm `4,48` điểm; tương tự `m4/ef40` mất `27,23` điểm recall nhưng chỉ mất `4,75` điểm catch. Nguyên nhân là mất hàng xóm đúng không đồng nghĩa với mất nhãn hữu ích: công thức tính điểm gian lận dùng trọng số `1/(distance+0,001)`, nên chỉ cần giữ được một hàng xóm rất gần là đã đủ quyết định điểm, hoặc hàng xóm thay thế có cùng nhãn thì kết quả cũng ít thay đổi. Về tham số, `m` nhỏ làm đồ thị thưa và thay đổi đường đi, còn `ef` nhỏ trực tiếp giới hạn phạm vi tìm kiếm.

Khi xem cả 3 lần build (`fraud.csv`, các nhóm lúc 16:30, 16:34–35 và 16:36–38), `m16/ef5` có recall `0,4740 / 0,4864 / 0,4755` và catch `0,8467 / 0,8836 / 0,8462`; còn `m4/ef40` có recall `0,7277 / 0,7700 / 0,8326` và catch `0,8440 / 0,8805 / 0,8725`. Giá trị catch giữa các nhóm chồng lấn lên nhau khá rõ, nên không thể chỉ nhìn vào một lần build để xếp hạng. Cần dùng song song recall SLO để kiểm chất lượng truy xuất và `catch@FPR` trên tập dữ liệu theo thời gian để kiểm mục tiêu nghiệp vụ. Việc một dòng ANN có catch nhỉnh hơn exact cũng chỉ là dao động mẫu, không chứng minh ANN tốt hơn exact nói chung.

**B3c.** ANN giúp giảm mạnh p99 và chi phí truy vấn trên tập đã đo, đổi lại phải tốn thời gian build, RAM cho index và chấp nhận sai số nhỏ. Nếu dữ liệu lên tới 100 triệu dòng, phép ngoại suy tuyến tính từ A2 cho p99 khoảng `21,482 × 100.000.000 / 70.119 ≈ 30.636 ms` (hơn 30 giây). Dù đây không phải benchmark thực tế, nó cho thấy exact kNN chắc chắn không khả thi ở quy mô lớn và bắt buộc phải dùng ANN kết hợp phân vùng/lọc hoặc phân tán. Tất nhiên cũng không thể lấy số đo trên PaySim 10 chiều để suy ra cho Cohere 768 chiều.

**B3d.** Bộ nhớ vector chỉ lưu các giao dịch quá khứ, nên khi xuất hiện thủ đoạn gian lận mới nằm xa các mẫu cũ, `catch` vẫn có thể tụt dù recall của ANN so với exact trên tập cũ vẫn cao. Vì vậy cần theo dõi `catch` theo thời gian, cập nhật nhãn mới và định kỳ đánh giá lại feature/index (với IVF có thể phải train lại nếu phân phối dữ liệu lệch đi). Tốc độ insert nhanh chỉ giải quyết chuyện cập nhật dữ liệu kịp thời, không giải quyết được việc thiếu nhãn mới hay data drift.

## Phần C: Lọc theo chi nhánh và RLS

Bảng tổng hợp từ toàn bộ 21 dòng trong `results/branch.csv` (lúc 16:39–16:40, 300 query/chi nhánh, `k=10`, `ef=40`). Tất cả các dòng đều có `foreign_rows=0`. Ký hiệu plan: `H` = HNSW; `B` = btree bitmap + sort; `QH` = Qdrant filtered HNSW; `QE` = đường exact dự đoán theo ngưỡng Qdrant.

| Chi nhánh (share) | Chế độ | Fill | Recall | p99 (ms) | Plan |
|---|---|---:|---:|---:|---|
| 1 (9,78%) | post-filter | 0,397 | 0,3680 | 2,731 | H |
| 1 | iterative-strict | 1,000 | 0,9207 | 2,978 | H |
| 1 | iterative-relaxed | 1,000 | 0,9297 | 2,772 | H |
| 1 | exact-btree | 1,000 | 1,0000 | 12,791 | B |
| 1 | rls | 0,397 | 0,3680 | 9,135 | H |
| 1 | rls-iterative | 1,000 | 0,9207 | 9,203 | H |
| 1 | qdrant | 1,000 | 0,9933 | 12,780 | QH |
| 18 (1,04%) | post-filter | 0,045 | 0,0440 | 2,142 | H |
| 18 | iterative-strict | 1,000 | 0,9010 | 25,283 | H |
| 18 | iterative-relaxed | 1,000 | 0,9550 | 10,717 | H |
| 18 | exact-btree | 1,000 | 1,0000 | 4,170 | B |
| 18 | rls | 0,045 | 0,0440 | 7,736 | H |
| 18 | rls-iterative | 1,000 | 0,9010 | 35,560 | H |
| 18 | qdrant | 1,000 | 1,0000 | 7,635 | QE |
| 95 (0,20%) | post-filter | 0,007 | 0,0070 | 2,907 | H |
| 95 | iterative-strict | 0,999 | 0,9243 | 46,640 | H |
| 95 | iterative-relaxed | 1,000 | 0,9750 | 38,014 | H |
| 95 | exact-btree | 1,000 | 1,0000 | 2,875 | B |
| 95 | rls | 0,007 | 0,0070 | 6,490 | H |
| 95 | rls-iterative | 0,999 | 0,9243 | 58,000 | H |
| 95 | qdrant | 1,000 | 1,0000 | 4,012 | QE |

**C1.** Nếu giả sử ứng viên phân bố độc lập với chi nhánh, số kết quả kỳ vọng sẽ xấp xỉ `40 × share`, và `fill` gần bằng `count / 10` khi `count < k`. Tính theo share làm tròn trong CSV, kỳ vọng `count` lần lượt là `3,912 / 0,416 / 0,080`, tương ứng `fill` là `0,3912 / 0,0416 / 0,0080` — rất sát với số đo thực tế `0,397 / 0,045 / 0,007`. HNSW post-filter và RLS cho `fill` giống hệt nhau vì cả hai đều lọc bỏ ứng viên ngoài chi nhánh sau khi chạy ANN. Với các chi nhánh nhỏ (~1%), người dùng rất dễ nhận danh sách thiếu hụt nặng hoặc rỗng hoàn toàn. Nếu test chỉ kiểm tra `foreign_rows=0` thì sẽ bỏ sót lỗi này; cần kiểm tra cả `fill/recall` lẫn isolation.

**C2.** Ở chi nhánh nhỏ nhất (95), post-filter vẫn chạy HNSW nên recall tụt thảm hại, trong khi `exact-btree` dùng bitmap btree + sort đạt `recall=1` với `p99=2,875 ms`. Ngược lại ở chi nhánh lớn (1), `exact-btree` lên tới `12,791 ms`. Vì vậy, hướng đi hợp lý là lọc theo chi nhánh trước và dùng exact khi tập dữ liệu nhỏ; còn với chi nhánh lớn thì dùng ANN kèm iterative scan và giới hạn tài nguyên. Ngưỡng chuyển đổi cụ thể cần đo theo số dòng, số chiều và tải thực tế chứ không áp cứng tỷ lệ phần trăm. Ngoài ra, dùng btree trong production vẫn phải đi kèm phân quyền chặt chẽ, không chạy bằng quyền superuser như lúc đo lab.

**C3.** Chế độ `relaxed` cho phép duyệt ứng viên theo thứ tự ít khắt khe hơn nên có thể đánh đổi giữa chất lượng và thời gian so với `strict`. Trong số liệu đo được, `relaxed` cho recall cao hơn, nhưng không thể mặc định lúc nào cũng vậy. Khi viết query cần dùng `CTE MATERIALIZED` và `ORDER BY d + 0` ở ngoài để giữ đúng thứ tự khoảng cách; nếu quên, kết quả dễ bị lệch thứ tự làm sai top-k hoặc bước rerank. Mức chênh p99 nhỏ như `2,978` so với `2,772 ms` chưa đủ để kết luận về hiệu năng vì mới đo 1 lượt. Cũng lưu ý là ở chi nhánh nhỏ, `strict` vẫn bị thiếu `k` (`fill=0,999`), tức là iterative scan cũng không bảo đảm đủ `k` tuyệt đối khi chạm giới hạn quét.

**C4.** Nguồn: `results/leak-20261207-164013.json`.

| Probe | Visible | Foreign | Ý nghĩa |
|---|---:|---:|---|
| Analyst + SET LOCAL | 1.864 | 0 | Đúng phạm vi branch |
| Analyst quên branch | 0 | 0 | Fail-closed |
| Pool giữ SET session | 17.605 | 17.605 | Rò ngữ cảnh request trước |
| View owner superuser | 180.000 | 178.136 | View vượt RLS |
| View security_invoker | 1.864 | 0 | Theo quyền caller |
| SECURITY DEFINER top-k | 10 | 8 | Hàm vượt RLS |
| SECURITY INVOKER top-k | 2 | 0 | Không rò, nhưng thiếu k |
| BYPASSRLS etl_job | 180.000 | 178.136 | Đặc quyền vượt policy |

Trong file JSON, `pass=true` nghĩa là kết quả khớp với kỳ vọng của probe (kể cả việc tái hiện thành công lỗ hổng rò rỉ). Bốn biện pháp khắc phục và test CI đề xuất (các test này chưa được chạy):
1. Dùng `SET LOCAL` cho role/branch trong phạm vi transaction từ danh tính đã xác thực; test CI bằng cách dùng chung 1 connection chạy liên tiếp cho branch A, branch B và request thiếu branch để chắc chắn không rò ngữ cảnh.
2. Tạo view với `security_invoker` và owner có quyền tối thiểu; test truy vấn qua view dưới role analyst phải không thấy dòng ngoài chi nhánh, thiếu ngữ cảnh thì trả rỗng.
3. Dùng hàm `SECURITY INVOKER` (trừ trường hợp đặc biệt được duyệt); test gọi hàm dưới role analyst với nhiều chi nhánh để kiểm tra isolation, `fill`, và rà soát `prosecdef` theo allowlist.
4. Tách riêng role ETL có `BYPASSRLS` khỏi ứng dụng; CI cần kiểm tra role ứng dụng có `NOBYPASSRLS`, không phải superuser, không `SET ROLE` sang ETL được, và rà soát các role đặc quyền. Cần nhớ `FORCE ROW LEVEL SECURITY` không chặn được superuser hay `BYPASSRLS`, và bản thân RLS cũng không tự xác thực ai được phép gán biến branch.

**C5.** Theo `branch.csv`, Qdrant chi nhánh 1 có `17.605` điểm (vượt ngưỡng ~`2.560`) nên dùng filtered HNSW; còn chi nhánh 18 và 95 có `1.864` và `358` điểm (dưới ngưỡng) nên chuyển sang exact. Cột Plan này do helper của lab suy ra từ số lượng điểm và `full_scan_threshold`, không phải trace trực tiếp từ server. Để dùng an toàn, payload index phải được tạo trước khi upload dữ liệu. Kiến trúc đề xuất là đặt một API nội bộ đứng trước: xác thực danh tính, lấy branch từ quyền trên server và ép filter vào mọi lệnh search; đồng thời chặn client gọi thẳng vào Qdrant. Đánh đổi là phải thêm lớp gateway, quản lý phân quyền và viết test chống sót filter, vì bản thân payload index không thể thay thế RLS.

## Phần D: Cuộc đua giờ cao điểm

Cấu hình tôi chọn: `qd-int8`, build mặc định (`opt=""`), `set="ef=64"`. Nguồn chính: `results/leaderboard.csv` (17:13:18) và `results/race-2A202603397-qd-int8-20261207-171318.json`. Theo `results/race-attempts.csv`, đây là 1 lượt chạy chính thức duy nhất (các lượt `churn` không tính).

| QPS/score | Recall | p99 (ms) | Errors | Ghosts | Insert lag p99 (s) | Erasure lag p99 (s) | Write ratio |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 4.428,6 | 0,9481 | 7,35 | 0 | 0 | 0,094 | 0,072 | 0,996 |

Lượt chạy đạt đủ cả 6 tiêu chí của race; `write_ratio` chưa làm tròn là `min(2.995/3.000, 239/240) = 0,995833`. Chỉ số `erasure_lag_p99_s` có được báo cáo nhưng không nằm trong 6 điều kiện pass/fail. Recall được kiểm tra trên tập dữ liệu sống trước bước maintenance, còn điểm số lấy theo p99 toàn lượt. Thứ hạng cuối cùng vẫn phụ thuộc vào lượt replay của giảng viên.

Năm lý do chọn cấu hình này:
1. Ở A3, máy bắt đầu bão hoà quanh 8–16 client (`3.388,6 → 3.493,8` QPS trong `ramp.csv`), nên cần kiểm chứng lại ở 16 client có ghi/xoá đồng thời thay vì tin vào số QPS chỉ đọc ở B1.
2. Ở B1, `qd-int8` với `ef=32` chỉ đạt recall `0,9030`, khá sát ngưỡng `0,90`; nâng lên `ef=64` kéo recall lên `0,9518` (`sweep.csv`, 16:25:24/37) để có khoảng an toàn khi chạy tải thật.
3. Ở B2, `ef=64` giữ recall ổn định `0,9518` nhưng QPS dao động khoảng `4,03%` (`sweep.csv`, 3 dòng lúc 16:28), nên không thể nhìn một con số QPS đơn lẻ mà cần replay trên máy chung.
4. Ở B3, `m16/ef5` có recall tụt xuống `0,4740` nhưng catch vẫn đạt `0,8467` (`fraud.csv`, 16:30:14), cho thấy recall và catch là hai thước đo khác nhau — race đạt recall chưa chứng minh được catch của Qdrant trên production.
5. Ở C, Qdrant đạt `fill=1, recall=1` ở chi nhánh 18 trong khi post-filter chỉ đạt `fill=0,045` (`branch.csv`); chọn Qdrant bắt buộc phải đi kèm thiết kế ép filter ở tầng API, vì bài race Cohere không kiểm tra phần cô lập dữ liệu này.

Trước lượt race thành công, có 2 lượt `churn` của Qdrant bị lỗi khởi tạo client muộn (`results/churn-qd-int8-20261207-165936.json` và `...-170413.json`), đến lượt thứ ba (`...-171007.json`) mới hết lỗi. Chưa rõ nguyên nhân gốc của lỗi này và vẫn giữ nguyên log, không xoá lượt lỗi. Vì vậy, việc qua một lượt race chưa thể bảo đảm mọi lần chạy sau đều ổn định tuyệt đối.

## Phần E: Memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Lựa chọn:** Kết hợp Postgres và Qdrant. Postgres giữ dữ liệu gốc, lineage và phân quyền; Qdrant đóng vai trò lớp truy xuất vector có thể tái tạo lại được, nhưng chỉ nên pilot sau khi kiểm chứng thêm về nghiệp vụ và an toàn.

**Bằng chứng:** Cấu hình `qd-int8/ef64` đạt `4.428,6` QPS, `p99 = 7,35 ms`, `recall = 0,9481` dưới tải race. Trên `branch.csv` (ở `ef=40`), chi nhánh ~1% đạt `fill=1, recall=1`. Tuy nhiên, các chỉ số nghiệp vụ trên PaySim mới chỉ đo trên Postgres (`catch` exact = `0,8915`, HNSW `m16/ef40` = `0,8783` trong `fraud.csv`), chưa đo `catch` của Qdrant nên không thể lấy số của Postgres gán cho cấu hình Qdrant được chọn.

**Cô lập dữ liệu:** Mọi request phải đi qua API nội bộ để xác thực danh tính, lấy mã chi nhánh từ quyền server và ép filter vào mọi lệnh tìm kiếm, đồng thời chặn truy cập trực tiếp vào Qdrant. Phía Postgres dùng role thường, bật RLS theo hướng fail-closed và dùng `SET LOCAL`. Các bài test ở C4 đã chỉ ra rủi ro rò rỉ từ connection pool, view owner, hàm `SECURITY DEFINER` và `BYPASSRLS`, nên cần bổ sung kiểm tra tự động trong CI và audit quyền định kỳ. Lưu ý là bài race không kiểm tra rò rỉ giữa các chi nhánh, và lab cũng chưa kiểm thử gateway production.

**Xoá dữ liệu và lưu trữ:** Đối chiếu trong phạm vi `docs/LEGAL_NOTES.md`: NĐ 356 (Điều 4 khoản 1 điểm k, khoản 2) quy định về dữ liệu giao dịch nhạy cảm và bảo vệ truy cập; Luật 91 (Điều 4 khoản 1 điểm d, Điều 14 khoản 1/3/5) quy định quyền yêu cầu xoá, xoá an toàn và thông báo nếu có lý do chính đáng chưa xoá được. Về kỹ thuật, cần gắn `customer_id` để phát lệnh xoá đồng bộ mọi vector liên quan, lưu tombstone nhằm tránh phát lại dữ liệu đã xoá khi restore hoặc chạy CDC. Trong race, `erasure_lag_p99_s = 0,072 s` và `0` ghost chỉ phản ánh độ trễ commit của writer, chưa đại diện cho toàn bộ quy trình xử lý yêu cầu xoá (NĐ 356 Điều 5 khoản 4 trong ghi chú nêu mốc phản hồi 2 ngày làm việc, xử lý 20 ngày, trường hợp bên thứ ba 30 ngày và gia hạn có điều kiện). Lab cũng chưa chứng minh việc xoá khỏi bản backup hay đĩa vật lý (VACUUM hay optimizer không tự chứng nhận chống khôi phục trái phép). Nếu có ngoại lệ lưu giữ hợp lệ theo Điều 19 (dẫn từ Điều 14 khoản 2), cần tách bản lưu giữ khỏi luồng tra cứu trực tuyến và chỉ mở cho người có thẩm quyền. (NĐ 13/2023 đã hết hiệu lực theo tài liệu lab).

**Phân cấp hệ thống và vận hành:** Chọn giả định cấp độ 3 cho thiết kế bài lab vì luồng phê duyệt thẻ phục vụ khách hàng 24/7 và không chấp nhận ngừng ngoài kế hoạch (đối chiếu Điều 5 khoản 4 điểm c TT 09/2020 trong `LEGAL_NOTES`). Giả định này chưa phải kết quả phân cấp được phê duyệt; nếu quy mô hoặc thành phần khác đạt mức cao hơn thì phải đánh giá lại toàn hệ thống theo Điều 5 khoản 7. Vector còn gắn `customer_id` phải được bảo vệ như dữ liệu còn liên kết được với khách hàng (Điều 4 khoản 3 về thông tin cá nhân), không coi embedding là dữ liệu vô danh; việc xếp vào thông tin bí mật theo khoản 4 còn phụ thuộc quy định nội bộ của ngân hàng. Về thiết kế, tôi chọn mã hoá khi lưu và truyền, phân quyền tối thiểu, ghi audit và xoá theo lineage. Theo Điều 22, 26, 28 trong ghi chú lab, nếu thêm Qdrant cần bổ sung quy trình backup/restore, log tập trung, phân công chủ sở hữu tài khoản dịch vụ, giám sát quyền và đối soát với Postgres. Cần kiểm tra lại văn bản chính thức và các sửa đổi TT sau năm 2020 trước khi kết luận tuân thủ.

**Rollback và giới hạn:** Cần giữ song song collection phiên bản cũ, cập nhật đồng thời và đối soát tombstone, chạy canary theo `catch@FPR` trước khi chuyển toàn bộ traffic; nếu chất lượng giảm thì chuyển routing về bản cũ và kiểm tra lại freshness/isolation. Thời gian rollback thực tế chưa được đo nên không thể cam kết dựa trên `build_s`. Ngoài ra, kết quả lab còn nhiều giới hạn: PaySim là dữ liệu mô phỏng, Cohere chỉ là proxy Wikipedia, tải đo là closed-loop (có coordinated omission), dữ liệu nhỏ nằm gọn trong RAM và máy sinh tải chạy chung tài nguyên với server. Do chưa đo open-loop, HA, drift, restore backup hay `catch` của Qdrant, bộ số liệu này chưa đủ căn cứ để phê duyệt lên production.

## Ghi chú dùng AI

Dùng Codex để hỗ trợ đọc tài liệu và mã nguồn nhằm lên checklist, giải thích các chỉ số, hướng dẫn câu lệnh và chẩn đoán lỗi kết nối/khởi tạo client. Toàn bộ các lệnh lab đều do tự chạy và lấy output; AI hỗ trợ đối chiếu các tệp CSV/JSON và tính toán các tỷ số từ số đo thực tế.
