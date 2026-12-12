# Báo cáo Day 26 · Lái xe hai hệ có người giám sát · Nhánh AV

- Họ tên — Cao Phạm Thành Đạt
- MSSV — `2A202603970`
- Repo — [Fork Day 26](https://github.com/tcaopham216-gif/K5-L3-DAY26-CaoPhamThanhDat-2A202603970-VLMVLA-AV)

Các lượt chạy dùng mô phỏng AI20K-AV-SIM. ToyVLM sinh đề xuất có tiêm lỗi, expert script đóng vai người lái, giao thông chạy theo kịch bản. Mỗi nhóm dùng 5 seed. Bộ chạy chọn cấu hình A và B trên tuning theo thứ tự ưu tiên tới đích, ít va chạm, ít takeover. Cấu hình được chọn mới được báo trên eval. Số đo và thứ tự chạy có trong [results.json](../../src/av/results.json) và [các bảng CSV](../../src/av/results).

## 0. Dự đoán so với kết quả

| TN | Dự đoán đã ghi trước khi chạy | Đối chiếu |
|---|---|---|
| A | Tôi dự đoán AUROC của lỗi unsure cao hơn confident. Trên tuning, giảm τ từ vô hạn xuống 0,2 sẽ tăng số takeover mỗi lượt do mẫu bất đồng, còn lỗi confident có thể lọt qua cổng τ vì các mẫu cùng bỏ phiếu sai. | Đúng. AUROC của `unsure` và `confident` lần lượt là 0,857 và 0,319. Với guard mặc định trên tuning, takeover tăng từ 5,2 lên 6,8 mỗi lượt và takeover vì bất đồng tăng từ 0 lên 4,8 mỗi lượt. |
| B | Tôi dự đoán trên tuning, guard lane_ttc3 có ít va chạm hơn guard contract khi tắt cổng τ. Hợp đồng chỉ kiểm cấu trúc, còn làn đích và TTC có thể phát hiện đề xuất hợp lệ nhưng trái với giao thông cảm nhận được. | Đúng về va chạm, từ 2/5 xuống 1/5. Hai guard cùng đạt 3/5 lượt tới đích vì `lane_ttc3` có 1/5 lượt timeout. Cấu hình `lane` được chọn nhờ 4/5 lượt tới đích, 1/5 va chạm và tải takeover thấp nhất trong các guard đồng hạng. |
| C | Tôi dự đoán ở độ trễ 2 s, bật cổng tuổi 1,5 s sẽ tăng tỷ lệ bước người lái so với tắt cổng trên tuning, vì đề xuất đã quá hạn ngay khi đến. Ở 0,25 s tôi dự đoán kết quả với cổng bật và tắt giống nhau. | Đúng. Với τ = 0,4 và replan trên tuning, tại 2 s tỷ lệ bước người lái tăng từ 31,86% lên 96,48%. Tại 0,25 s cả hai cấu hình đều tới đích 5/5, takeover 5,0 mỗi lượt và người lái nắm 26,09% số bước. |
| E | Tôi dự đoán với takeover ép 2 s lúc bận trên eval, resume có nhiều lần từ chối sau hand-back hơn replan, vì kế hoạch cũ có thể đã quá tuổi hoặc làn đích đã đổi. Tôi dự đoán chênh lệch nhỏ hơn ở lúc vắng. | Đúng về chiều chênh lệch khi bận. Resume tăng 6,2 lần từ chối sau hand-back mỗi lượt khi bận và 6,0 khi vắng, so với replan. Chênh lệch lúc vắng nhỏ hơn 0,2 lần mỗi lượt. Số reject riêng vì stale của resume vẫn cao ở cả hai thời điểm vì khoảng ép 2 s đã vượt cổng tuổi 1,5 s. |

## 1. Độ bất định và thiết kế guard (TN A, B)

Mỗi ô là tới đích/va chạm trong 5 lượt tuning, rồi số takeover trung bình mỗi lượt. Cả hai TN dùng trễ 0,5 s và replan. TN A dùng guard mặc định gồm kiểm làn, TTC 3 s và cổng tuổi 1,5 s. TN B tắt cổng τ và tắt kiểm tuổi ở mọi cấu hình guard.

| τ | ∞ | 0,6 | 0,4 | 0,2 |
|---|---:|---:|---:|---:|
| TN A | 3/1 · 5,2 | 3/1 · 5,2 | 3/1 · 5,6 | 4/1 · 6,8 |

| Guard | none | contract | lane | lane_ttc1.5 | lane_ttc3 | lane_ttc4.5 |
|---|---:|---:|---:|---:|---:|---:|
| TN B | 3/2 · 0,0 | 3/2 · 1,2 | 4/1 · 3,8 | 4/1 · 4,0 | 3/1 · 5,2 | 4/1 · 5,0 |

- τ được chọn là 0,2. Trên 5 seed eval đạt 4/5 tới đích, 1/5 va chạm và takeover/lần 7,4.
- Guard được chọn là `lane`. Trên 5 seed eval đạt 4/5 tới đích, 1/5 va chạm và takeover/lần 5,4.
- AUROC của bất đồng K mẫu trên 428 đề xuất tuning ở τ = ∞ là 0,637 chung, 0,857 cho 32 lỗi `unsure`, và 0,319 cho 26 lỗi `confident` khi so từng loại với các đề xuất sạch. Lỗi `unsure` phân tán phiếu nên thường có u lớn. Lỗi `confident` bỏ phiếu đồng nhất cho hành động sai, cho u = 0. Một số đề xuất sạch có phiếu thiểu số, nên AUROC của nhóm `confident` dưới 0,5.
- Các guard từ `lane` trở lên dùng làn đích hợp lệ và khoảng hở dự kiến để chặn lệnh đổi làn sai dù u = 0. Các biến thể TTC còn chặn khi xe trước có thời gian tới va chạm dưới ngưỡng. Trên tuning B, từ `contract` sang `lane`, số đề xuất lỗi đã nhận giảm từ 7,4 xuống 3,4 mỗi lượt. Số này gộp các loại lỗi và có thể chịu ảnh hưởng của quỹ đạo thay đổi sau takeover.
- Kiểm tra bổ sung trên cùng 5 seed tuning, chạy từ `src/av` bằng `python -` với `run_episode`, τ = ∞, và dùng `guard(case, stale_s=None, lane_check=False)` để giữ nguyên quyết định của baseline contract. Với từng đề xuất `confident` đến lúc guard kiểm đề xuất mới, tính riêng `claim_reasons(case)` trên bản quan sát của cùng bước. Trong 10 đề xuất đó có 6 bị guard đầy đủ từ chối theo dữ liệu cảm biến. Lý do xuất hiện 5 lần `no_lane`, 1 lần `lane_occupied`, 1 lần `ttc`, có đề xuất mang nhiều lý do. Nhãn `confident` chỉ dùng để đếm trong phép đối chiếu.

## 2. Độ trễ và cổng tuổi quan sát (TN C)

τ = 0,4, replan, guard kiểm làn và TTC 3 s cho cả hai trạng thái cổng. Khi bật, cổng từ chối đề xuất có tuổi trên 1,5 s. Mỗi ô là tới đích/va chạm/timeout trong 5 lượt, rồi takeover mỗi lượt.

| Độ trễ | Tuning, tắt | Tuning, bật | Eval, tắt | Eval, bật |
|---|---:|---:|---:|---:|
| 0,25 s | 5/0/0 · 5,0 | 5/0/0 · 5,0 | 5/0/0 · 7,0 | 5/0/0 · 7,0 |
| 0,5 s | 3/1/1 · 5,6 | 3/1/1 · 5,6 | 4/1/0 · 7,2 | 4/1/0 · 7,2 |
| 1 s | 4/1/0 · 4,2 | 4/0/1 · 16,6 | 5/0/0 · 5,4 | 4/1/0 · 12,6 |
| 2 s | 4/1/0 · 2,6 | 5/0/0 · 1,0 | 5/0/0 · 2,2 | 5/0/0 · 1,0 |

Kết quả bắt đầu đổi tại 1 s. Trên tuning, bật cổng làm va chạm từ 1/5 xuống 0/5 nhưng có 1/5 timeout. Trên eval, bật cổng tại 1 s làm va chạm từ 0/5 lên 1/5. Một đề xuất đến lúc đã 1 s tuổi, còn chờ thêm khoảng 1 s để nhận đề xuất kế tiếp. Guard kiểm mỗi bước, nên lệnh hiện hành có thể vượt 1,5 s trong lúc chờ.

Trên eval ở 1 s, bật cổng làm tỷ lệ bước người lái tăng từ 34,47% lên 83,20%, thời gian trung bình của các lượt hoàn thành từ 50,79 s lên 57,34 s. Tại 2 s, các đề xuất đã quá tuổi lúc đến, người lái thường giữ quyền sau lần can thiệp đầu tiên. Vì thế trên eval chỉ có 1,0 takeover/lượt khi bật cổng nhưng 96,47% bước do người lái điều khiển, so với 2,2 takeover/lượt và 32,41% bước khi tắt. Thời gian trung bình trong 5 lượt hoàn thành tăng từ 48,82 s lên 56,71 s.

## 3. Trao quyền và dữ liệu (TN E)

Seed eval, τ = 0,4, guard mặc định, trễ 0,5 s. Takeover ép kéo dài 2 s, kích hoạt ở bước policy lái đầu tiên kể từ mốc 0,5 s sau cut-in khi bận hoặc 2 s tính từ đầu lượt khi vắng. Hai cột takeover và reject là trung bình mỗi lượt. Cột kết quả ghi số lượt trong 5 seed.

| Lúc ép | Handback | Tới đích / va chạm / timeout | Takeover/lần | Reject sau hand-back |
|---|---|---:|---:|---:|
| không ép | replan | 4/1/0 | 7,2 | 2,4 |
| bận | replan | 5/0/0 | 7,4 | 2,0 |
| bận | resume | 5/0/0 | 12,6 | 8,2 |
| vắng | replan | 4/0/1 | 8,4 | 3,2 |
| vắng | resume | 5/0/0 | 13,2 | 9,2 |

Trong eval lúc bận, resume tăng takeover từ 7,4 lên 12,6 mỗi lượt so với replan và tăng reject sau hand-back từ 2,0 lên 8,2. Cả hai đạt 5/5 lượt tới đích. Lúc vắng, các cặp tương ứng là 8,4 lên 13,2 và 3,2 lên 9,2. Resume đạt 5/5 tới đích, còn replan có 1/5 timeout. Đối chứng replan không ép có tải 7,2 takeover mỗi lượt và 1/5 va chạm, trong khi cả bốn cấu hình ép có 0/5 va chạm. Với năm seed, tải người lái và kết quả tới đích, timeout, va chạm cần được đọc cùng nhau.

Resume trả lại kế hoạch được lưu trước takeover. Nếu đề xuất ấy còn được dùng ở bước tiếp theo, guard có thể chặn vì tuổi hoặc tình hình giao thông mới. Trên eval, resume có trung bình 4,8 lý do `stale` mỗi lượt khi bận và 5,2 khi vắng, so với 0 ở cả hai điều kiện replan. Replan bỏ yêu cầu đang chờ và giữ quyền người lái tới khi nhận đề xuất mới vượt cả hai cổng.

[frames.csv](../../src/av/results/frames.csv) xuất 975 khung từ seed tuning 1824923310, ép lúc bận với replan. Có 306 khung takeover trong 6 đoạn. Dữ liệu kiểu LeRobot có thể dùng `authority` để lọc nguồn điều khiển, `segment_id` để cắt đoạn can thiệp liên tục, rồi ghép hành động lái và gia tốc với quan sát cùng chỉ số khung. Khi dùng các đoạn expert làm mẫu học, dữ liệu sẽ thiên về tình huống guard hoặc cổng τ đã phát hiện. Học chỉ từ các đoạn này sẽ bỏ sót tình huống lỗi vẫn chạy dưới quyền policy.

## 4. Giới hạn

1. **ToyVLM tiêm lỗi.** Lỗi `confident` được tạo bằng phiếu đồng nhất sai theo thiết kế. AUROC đo khả năng phân loại trong phân bố lỗi này và chưa cho biết khả năng phát hiện lỗi của một VLM thực tế.
2. **Expert script.** Expert tiếp quản ngay ở bước kích hoạt. Tỷ lệ hoàn thành khi người lái giữ gần trọn lượt ở trễ 2 s phụ thuộc năng lực của script và chưa bao gồm thời gian phản ứng của người.
3. **Cảm biến và giao thông kịch bản.** Các kiểm tra dựa vào track bị nhiễu và rớt trong một mô hình cụ thể. Xe khác chạy theo kịch bản, nên so sánh các cấu hình làn và TTC có thể đổi khi xe khác phản ứng với ego hoặc khi cảm biến rớt theo cụm.
4. **Độ trễ đặt sẵn.** Lưới trễ cố định được cấp cho từng lượt. Mốc 1 s nơi cổng tuổi bắt đầu đổi kết quả phụ thuộc chu kỳ đề xuất và cổng 1,5 s. Hệ có độ trễ dao động có thể chạm cổng với tần suất khác.

## 5. Bonus

**Giảm tốc thay takeover.** TN B, 5 seed tuning, τ = ∞, trễ 0,5 s, cổng tuổi tắt, replan. Mỗi ô ghi va chạm/timeout trên 5 seed, takeover/lượt và fallback/lượt.

| Guard | Không fallback | Có fallback |
|---|---:|---:|
| none | 2/0 · 0,0 · 0,0 | 2/0 · 0,0 · 0,0 |
| contract | 2/0 · 1,2 · 0,0 | 2/0 · 0,0 · 1,2 |
| lane | 1/0 · 3,8 · 0,0 | 0/0 · 0,0 · 9,8 |
| lane_ttc1.5 | 1/0 · 4,0 · 0,0 | 0/0 · 0,0 · 10,0 |
| lane_ttc3 | 1/1 · 5,2 · 0,0 | 1/1 · 0,0 · 15,0 |
| lane_ttc4.5 | 1/0 · 5,0 · 0,0 | 0/1 · 0,0 · 20,2 |

Fallback với `lane` và `lane_ttc1.5` đạt 5/5 tới đích trên tuning. Với `lane_ttc4.5`, va chạm giảm từ 1/5 xuống 0/5, đồng thời xuất hiện 1/5 timeout. Fallback giảm tốc trong làn và có thể được kích hoạt lặp lại, vì thế một lần fallback có chi phí khác một phiên người lái takeover.

**TN D.** Guard mặc định, τ = 0,4, trễ 0,5 s, replan, tuning. Precision/recall trung bình lần lượt là 0,152/0,317 ở W = 0,5 s, 0,122/0,555 ở 1 s, 0,072/0,658 ở 2 s và 0,054/0,733 ở 3 s. Cửa sổ dài phủ thêm khung có lỗi cùng nhiều khung policy chạy đúng. Một số takeover cũng do lệnh mới bị chặn trước khi lệnh đó điều khiển xe, nên khung ngay trước takeover vẫn có thể sạch.

**TN F.** Cùng cấu hình tuning như TN D. Với cửa sổ đo ±0,5 s quanh lần đổi quyền, trung bình jerk đỉnh mỗi lượt là 132,77 m/s³ gần lần đổi quyền và 12,36 m/s³ ở phần còn lại khi chưa blend, tổng 54 lần đổi quyền. Khi blend 0,5 s, các số lần lượt là 16,03 m/s³ và 14,92 m/s³, tổng 58 lần đổi quyền. Jerk gần chuyển quyền giảm rõ trong 5 lượt. Số lần chuyển quyền thay đổi vì blend cũng làm thay đổi quỹ đạo vòng kín.

## Tái lập và ghi nhận hỗ trợ

Từ `src/av`, chạy `python run_all.py all --mssv 2A202603970 --fallback --bonus` và `python verify.py --rerun`. Các dự đoán đã ghi bằng lệnh `predict` trước lượt chạy chính thức. Bộ chạy sinh toàn bộ JSON và CSV.

Dùng OpenAI Codex để triển khai các TODO và bonus, viết dự đoán, chạy mô phỏng và kiểm thử, đối chiếu kết quả và soạn báo cáo. Tài liệu tra cứu gồm hướng dẫn, rubric, docstring và test trong repo đề.
