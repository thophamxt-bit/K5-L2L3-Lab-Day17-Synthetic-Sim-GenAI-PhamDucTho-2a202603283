# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Cảnh ngã tư đô thị chập tối, mặt đường có độ bóng ướt phản chiếu đèn nhưng không thấy rõ hạt mưa rơi hay sương mù như kịch bản S-01 (`mưa 42, sương 12`). Xe buýt #1 nằm vuông góc chắn ngang cả hai làn đường qua vạch vàng đôi (vị trí khá khiên cưỡng so với lưu thông thực tế); người đi bộ #3 bước ngang ngay phía trước thân xe, không có xe hay người nào khác trên đường (mật độ quá thưa so với yêu cầu tối đa 40 xe / 20 người).
- Nhận xét nhãn: Có 2 đối tượng hiển thị là `bus #1` (`579×242 px`, `vis=0,99`) và `person #3` (`42×128 px`, `vis=1,00`); box và mask bám sát thân xe, gương chiếu hậu và người đi bộ, không bị thiếu nhãn vật thể thấy được. Trong `objects.json` còn 14 đối tượng `bbox_xywh=null` bị che hoàn toàn cần lọc bỏ khi tạo tập train.
- Cần cải thiện kịch bản: Đặt xe buýt đỗ song song sát lề phải thay vì chắn ngang vạch vàng đôi, bổ sung thêm xe lưu thông ở làn đối diện và tăng hiệu ứng hạt mưa rơi (`precipitation` 65–80) để đúng bối cảnh đêm mưa.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Lỗi vật lý nghiêm trọng — đuôi xe buýt #1 leo lên dải phân cách giữa bên trái và một cây xanh trên dải phân cách mọc đâm xuyên thẳng qua thân xe (lá cây phủ lên cửa sổ sau, thân cây lòi dưới gầm). Đầu xe gần tường chắn bê tông bên phải, người đi bộ #3 đi sát đầu xe; đường vắng tanh và không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`659×271 px`, `vis=0,94` do tán cây che một phần) và `person #3` (`48×145 px`, `vis=1,00`) có mask/box bám đúng vùng nhìn thấy, nhưng vì xe buýt bị lỗi xuyên cây nên cả mẫu này không đạt chuẩn vật lý để huấn luyện trực tiếp; ngoài ra còn 39 đối tượng `null` trong `objects.json`.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm (`collision check`) và không sinh xe buýt đè lên dải phân cách hoặc sát vật tĩnh (cây, tường); loại bỏ ảnh lỗi xuyên vật thể ở bước lọc tự động.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh giao lộ có đèn tín hiệu giao thông và đèn đường phía sau, ánh sáng chập tối khá ổn nhưng mặt đường chỉ hơi bóng, thiếu hạt mưa rơi và sương mù. Xe buýt #1 chắn ngang toàn bộ lòng đường giao lộ, người đi bộ #3 đi phía trước thân xe (`vis=1,00`), toàn bộ giao lộ rộng nhưng không có bất kỳ phương tiện hay người đi bộ nào khác.
- Nhận xét nhãn: `bus #1` (`569×240 px`, `vis=0,99`) và `person #3` (`40×120 px`, `vis=1,00`) có box và mask rất sát, sạch, không thiếu nhãn; 5 đối tượng `null` trong JSON không xuất hiện trên ảnh.
- Cần cải thiện kịch bản: Bổ sung thêm 3–5 xe con dừng chờ đèn đỏ ở các hướng giao lộ và thêm người đi bộ đang ló ra từ sau đuôi/đầu xe buýt để tạo đúng ca che khuất nguy hiểm của S-01.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đoạn đường có dải phân cách bên trái và tường chắn bê tông bên phải; đuôi xe buýt #1 vẫn bị đặt đè lên dải phân cách ngay sát gốc cây (tán lá che góc trên trái xe), người đi bộ #3 đứng ngay mép dải phân cách trước bánh sau xe buýt. Điểm cộng là có thêm 1 ô tô con (`car #16`) đang chạy ở nhánh đường bên phải.
- Nhận xét nhãn: 3 đối tượng hiển thị gồm `bus #1` (`533×230 px`, `vis=0,93`), `person #3` (`44×123 px`, `vis=1,00`) và `car #16` (`129×39 px`, `vis=1,00`) đều có box/mask khớp sát phần nhìn thấy, không bỏ sót vật nào; nên giữ `car #16` vì kích thước rõ ràng (`3.487 px`), nhưng lọc 34 đối tượng `null`.
- Cần cải thiện kịch bản: Dịch chuyển vị trí spawn xe buýt ra khỏi dải phân cách và cây xanh, đồng thời cho người đi bộ bước từ phía sau xe buýt ra lòng đường thay vì đứng sát dải phân cách.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Camera rất gần xe buýt (`713×316 px`, gần chiếm hết chiều ngang khung hình); đầu xe buýt bên phải đâm sát/chạm vào chậu hoa trên vỉa hè lát gạch. Người đi bộ #3 đi qua ngay trước xe, mặt đường bóng mờ nhưng thiếu vệt mưa. Phía xa bên phải đầu xe buýt có một xe màu đỏ (dạng xe buýt/van) đứng trên đường.
- Nhận xét nhãn: `bus #1` (`vis=0,99`) và `person #3` (`vis=1,00`) bám sát tốt. Tuy nhiên có 2 vấn đề nhãn rõ rệt: (i) `car #4` (`77×5 px`, `vis=0,01`, chỉ 55 pixel) là một vệt siêu mảnh lấp ló dưới gầm xe buýt — cần **lọc bỏ** vì gần như không nhận diện được; (ii) xe màu đỏ ở nền xa bên phải đầu xe buýt không có nhãn (có thể là vật tĩnh hoặc bị thiếu nhãn).
- Cần cải thiện kịch bản: Tăng khoảng cách camera–xe buýt về 10–14 m để tránh lấp khung hình, kiểm tra khoảng trống vỉa hè tránh chạm chậu hoa, và áp ngưỡng lọc nhãn `visibility >= 0,10` hoặc `height >= 15 px`.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khu dân cư chập tối có hàng rào và nhà bên phải, tường bê tông bên trái; đầu xe buýt #1 leo hẳn lên mép vỉa hè phải sát hàng rào, thân xe chắn ngang đường cong. Người đi bộ #3 đi hướng sang phải ngay trước xe; đường hoàn toàn vắng, không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`628×255 px`, `vis=0,98`) và `person #3` (`44×138 px`, `vis=1,00`) có box và mask chính xác, sạch sẽ, không bỏ sót vật thể nhìn thấy; 10 đối tượng `null` không hiện trên khung hình.
- Cần cải thiện kịch bản: Giữ xe buýt hoàn toàn trong lòng đường (không leo vỉa hè), thay đổi mẫu nhân vật người đi bộ (hiện vẫn lặp cùng 1 nhân vật nam) và bổ sung thêm phương tiện chạy ngược chiều.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Cảnh đường rộng nhiều làn gần tòa nhà gạch đỏ bên phải và dải phân cách bên trái; đuôi xe buýt #1 chạm mép dải phân cách, người đi bộ #3 đi trước thân xe. Khá sát S-01 về mặt có nhiều xe hơn: có ô tô con `car #12` chạy tới ở làn trái và `car #7` phía sau xe buýt (thấy ánh đèn hậu đỏ phản chiếu dưới gầm).
- Nhận xét nhãn: `bus #1` (`vis=0,99`), `person #3` (`vis=1,00`) và `car #12` (`207×71 px`, `vis=0,94`, cắt nhẹ ở mép trái) đều gán rất sát và nên giữ. Riêng `car #7` (`82×18 px`, `vis=0,18`, 885 pixel) chỉ lộ phần gầm và cản dưới gầm xe buýt — rất khó nhận diện là ô tô nếu không có ngữ cảnh, nên cân nhắc đánh dấu `occluded` nặng hoặc lọc nếu ngưỡng `vis >= 0,20`.
- Cần cải thiện kịch bản: Đặt xe con phía sau lệch sang trái/phải thân xe buýt để lộ ít nhất 30–50% thân xe thay vì chỉ ló gầm, đồng thời thêm người đi bộ khuất một phần sau xe buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: **Bối cảnh bất hợp lý với kịch bản S-01** — cảnh diễn ra bên trong đường hầm kín (tường gạch trắng bên phải, cột bê tông lớn bên trái), nhưng mặt đường trong hầm vẫn ướt bóng loáng như ngoài trời mưa, xe buýt #1 đỗ ngang bịt kín từ cột đến tường hầm, và người đi bộ #3 lại băng qua đường trong hầm xe cơ giới.
- Nhận xét nhãn: `bus #1` (`606×260 px`, `vis=0,99`) và `person #3` (`49×138 px`, `vis=1,00`) khớp sát, nhưng `car #2` (`38×9 px`, `vis=0,03`, 185 pixel) chỉ là một vệt xanh siêu mỏng dưới đuôi xe buýt đè sát chân `person #3` — cần **lọc bỏ** vì gây nhiễu nhãn nặng.
- Cần cải thiện kịch bản: Cấm sinh kịch bản người đi bộ băng qua đường bên trong đường hầm (lọc bỏ các waypoint trong tunnel của Town03), và áp ngưỡng loại bỏ box `visibility < 0,10`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố trước tòa nhà trắng có cục nóng điều hòa bên phải; bánh trước xe buýt #1 leo lên vỉa hè bên phải, thân xe chắn ngang hai làn đường. Người đi bộ #3 bước sang phải trước thân xe; mặt đường ướt phản chiếu đèn nhưng không thấy vệt mưa rơi và không có xe hay người khác.
- Nhận xét nhãn: `bus #1` (`614×275 px`, `vis=0,99`) và `person #3` (`43×133 px`, `vis=1,00`) có box và mask chuẩn xác, không thiếu nhãn vật thể thấy được; 6 đối tượng `null` cần lọc khỏi JSON khi huấn luyện.
- Cần cải thiện kịch bản: Ràng buộc vị trí bánh xe buýt nằm trong lòng đường (không leo vỉa hè), thêm xe đỗ ven đường hoặc xe đi tới ở làn trái và thay đổi ngoại hình/tư thế người đi bộ.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư tối hơn các ảnh trước, có bãi cỏ bên phải; bánh trước xe buýt #1 lấn hẳn lên bãi cỏ lề phải, người đi bộ #3 quay sang trái đứng ngay trước bánh sau. Khung cảnh rất trống trải (không xe khác), thiếu hạt mưa rơi và sương mù.
- Nhận xét nhãn: `bus #1` (`604×255 px`, `vis=0,98`) và `person #3` (`45×129 px`, `vis=1,00`) có box/mask bám sát, không có nhãn rác hiển thị (3 đối tượng `null`).
- Cần cải thiện kịch bản: Không đặt xe buýt lao lên bãi cỏ lề đường; tận dụng đoạn đường cong để đặt xe buýt chạy/đỗ theo độ cong làn đường nhằm tạo góc nhìn phối cảnh tự nhiên hơn thay vì góc chính diện 90°.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường thẳng rộng có tường gạch đỏ và cây rụng lá bên phải; bề mặt nhựa đường ở tiền cảnh lộ rõ vân ô vuông lặp (texture tiling) trông giả. Xe buýt #1 chắn ngang đường, đầu xe sát mép cỏ phải; người đi bộ #3 quay sang trái ở giữa xe, không có xe hay người khác, không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (`544×239 px`, `vis=0,99`) và `person #3` (`38×115 px`, `vis=1,00`) có box và mask sát vật, không thiếu nhãn; chỉ có 1 đối tượng `null`.
- Cần cải thiện kịch bản: Cải thiện độ tự nhiên mặt đường bằng vũng nước/hạt mưa rõ hơn, bổ sung thêm xe chạy phía xa và cho người đi bộ xuất hiện ở mép đầu/đuôi xe buýt để tạo ca che khuất một phần.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Khu chung cư có dãy cửa cuốn gara bên phải; xe buýt #1 ở rất gần camera (`680×302 px`), đỗ chắn ngang vạch vàng đôi. Người đi bộ #3 đứng gần bánh sau quay sang trái (`vis=1,00`); đường trống không có phương tiện phụ và thiếu hiệu ứng mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0,98`) và `person #3` (`52×146 px`, `vis=1,00`) có box/mask sát tốt, không bị thiếu nhãn; trong JSON có tới 34 đối tượng `null` bị xe buýt và nhà che hoàn toàn.
- Cần cải thiện kịch bản: Đa dạng hóa khoảng cách (12–20 m) và góc xoay xe buýt (30°–60° hoặc song song) thay vì liên tục đặt chính diện sát camera; thêm người đi bộ trên vỉa hè trước dãy gara.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: **Lặp lại đoạn đường tường chắn bê tông** (giống ảnh #02, #04). Đầu xe buýt #1 húc sát tường chắn bên phải (đèn pha chiếu thẳng vào tường chỉ cách vài chục cm — bất khả thi về vật lý), người đi bộ #3 đi trước thân xe. Có ô tô phía sau lấp ló bên trái đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0,99`) và `person #3` (`36×113 px`, `vis=1,00`) bám sát tốt. `car #17` (`23×29 px`, `vis=0,27`, 410 pixel) ló đầu xe bên trái đuôi xe buýt là ca che khuất hữu ích nên giữ (kèm cờ `occluded`). Ngược lại `car #2` (`80×6 px`, `vis=0,03`, 144 pixel) chỉ là khe gầm 6 px dưới đuôi xe buýt — cần **lọc bỏ**.
- Cần cải thiện kịch bản: Giảm tần suất lấy mẫu lặp tại đoạn tường chắn này, không spawn xe buýt cắm đầu vào tường, và tự động lọc box có `visibility < 0,10` hoặc `height < 12 px`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: **Gần như trùng hệt bối cảnh ảnh #04** (`1ec8b76a.png`) — cùng đoạn tường chắn bê tông, cùng dải phân cách, cùng ô tô con đi ở nhánh phải. Đuôi xe buýt #1 vẫn leo lên dải phân cách bên trái, người đi bộ #3 đi trước thân xe, không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`615×263 px`, `vis=0,99`), `person #3` (`48×140 px`, `vis=1,00`) và `car #14` (`181×59 px`, `vis=0,97`, cắt nhẹ mép phải) đều có box và mask rất sát, sạch; lọc 30 đối tượng `null`.
- Cần cải thiện kịch bản: Giãn khoảng cách không gian/thời gian giữa các frame lấy mẫu (hoặc chuyển sang tuyến đường/bản đồ khác) để tránh trùng lặp khung cảnh như cặp ảnh #04 và #14.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp đoạn tường chắn bê tông (#02, #04, #13, #14). Đuôi xe buýt #1 leo lên dải phân cách và **đâm sát/xuyên vào cột đèn đường** (chân cột đèn ló dưới gầm đuôi xe, thân cột nhô lên phía trên nóc xe). Người đi bộ #3 đi sát đầu xe bên phải; đường hoàn toàn trống và thiếu hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`564×230 px`, `vis=0,98`) và `person #3` (`38×122 px`, `vis=1,00`) khớp đúng vùng hiển thị, nhưng ảnh có lỗi xuyên cột đèn nên giảm tính chân thực; có tới 41 đối tượng `null` trong JSON.
- Cần cải thiện kịch bản: Kiểm tra va chạm với cột đèn/cây trên dải phân cách trước khi chụp frame và hạn chế chọn lặp đoạn đường hẹp có tường chắn.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường khu dân cư hẹp có ghế gỗ và thùng rác nghiêng trên vỉa hè phải. Điểm tốt là có **2 người đi bộ khác nhau** (`person #3` đi sát bánh trước xe buýt và nữ đi bộ `person #7` đứng trên vỉa hè phải nhìn thẳng camera). Tuy nhiên xe buýt #1 chắn bít từ vỉa hè trái sang vỉa hè phải (gương chiếu hậu gần chạm đầu `person #7`) và vẫn không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (`629×271 px`, `vis=0,98`), `person #3` (`48×145 px`, `vis=1,00`) và `person #7` (`53×187 px`, `vis=1,00`) đều có box/mask cực sát và rõ nét — đây là một trong số ít ảnh có đa dạng nhân vật đi bộ và không có nhãn nhiễu hiển thị (chỉ 4 `null`).
- Cần cải thiện kịch bản: Giữ hướng đa dạng nhiều người đi bộ như ảnh này, nhưng đặt xe buýt đỗ song song lề đường và cho `person #7` hoặc `person #3` bị che một phần bởi đầu xe buýt thay vì cả hai đều `vis=1,00`.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Lặp lại khu vực đường tường gạch đỏ gần cầu vượt (tương tự ảnh #11), xe buýt #1 ở gần hơn (`656×298 px`), chắn ngang làn vạch vàng đôi, đầu xe chạm mép lề phải. Người đi bộ #3 quay sang trái gần bánh sau; mặt nhựa đường vẫn lộ vân ô vuông giả, không có xe khác hay vệt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0,98`) và `person #3` (`53×148 px`, `vis=1,00`) có box/mask chuẩn xác, không bỏ sót vật thể; chỉ có 1 đối tượng `null`.
- Cần cải thiện kịch bản: Tránh lặp cùng tuyến đường với ảnh #11, thay đổi mẫu xe buýt/màu sơn và thêm xe con di chuyển ở làn bên trái để tăng độ khó bối cảnh.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt #1 nằm rất gần camera (`726×292 px` — lớn nhất lô), đuôi xe leo lên vỉa hè trái còn đầu xe gần chạm hàng rào gỗ trắng bên phải, chắn kín chiều ngang mặt đường. Người đi bộ #3 quay sang trái ở giữa xe; thiếu hoàn toàn xe phụ và hiệu ứng mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0,99`) và `person #3` (`52×163 px`, `vis=1,00`) có box và mask rất sát, sạch; 26 đối tượng `null` không hiển thị.
- Cần cải thiện kịch bản: Giữ khoảng cách camera tối thiểu 12 m và đặt xe buýt đúng chiều làn đường để không bị đuôi leo vỉa hè, đầu chạm hàng rào.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Cảnh ngã tư rộng buổi tối có đèn tín hiệu đỏ hai bên và tòa nhà gạch đỏ khá tự nhiên; xe buýt #1 nằm ngang ngay vạch dừng/giao lộ, người đi bộ #3 đi ngang phía trước (góc nghiêng hẹp). Tuy nhiên ngã tư hoàn toàn vắng xe cộ và không có vệt mưa rơi rõ rệt.
- Nhận xét nhãn: `bus #1` (`582×237 px`, `vis=0,99`) và `person #3` (`27×126 px`, `vis=1,00`) được gán box/mask chuẩn xác, không sót nhãn (4 `null`).
- Cần cải thiện kịch bản: Bổ sung dòng xe dừng chờ đèn đỏ ở hai hướng cắt ngang và đặt thêm người đi bộ đang sang đường từ phía sau xe buýt trên vạch kẻ qua đường.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường dưới gầm cầu vượt trên cao; đầu xe buýt #1 và gương chiếu hậu bên phải **ép sát/va chạm trực tiếp vào trụ bê tông cầu vượt** lớn nằm trên vỉa hè phải. Người đi bộ #3 đi phía trước bánh trước xe buýt; ánh sáng dưới gầm cầu tương đối ổn nhưng không có xe khác và thiếu hạt mưa.
- Nhận xét nhãn: `bus #1` (`594×258 px`, `vis=0,99`) và `person #3` (`41×128 px`, `vis=1,00`) có box và mask bám sát phần nhìn thấy, không thiếu nhãn; 14 đối tượng `null`.
- Cần cải thiện kịch bản: Thêm kiểm tra khoảng cách an toàn tới trụ cầu vượt (`>= 2 m`) trước khi sinh xe buýt, đồng thời thêm phương tiện chạy dọc dưới gầm cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư phía trước cầu vượt có đèn đỏ bên phải; xe buýt #1 chắn ngang đường, người đi bộ #3 đi gần đuôi xe. Điểm tích cực là có ô tô con `car #4` bật đèn pha sáng loáng phản chiếu trên mặt đường ướt đang ló nửa thân xe phía sau đuôi xe buýt — rất gần tinh thần kịch bản che khuất của S-01.
- Nhận xét nhãn: `bus #1` (`vis=0,98`), `person #3` (`vis=1,00`) và `car #4` (`129×77 px`, `vis=0,58`) đều bám sát tốt và nên giữ `car #4` làm ca che khuất điển hình. Tuy nhiên `car #2` (`6×2 px`, `vis=0,00`, chỉ 9 pixel) là một chấm xanh li ti sát bánh sau xe buýt — **bắt buộc lọc bỏ**.
- Cần cải thiện kịch bản: Nhân rộng kiểu bố cục có xe khuất một phần như `car #4`, áp dụng tương tự cho người đi bộ ló ra sau xe buýt, và xóa triệt để mọi nhãn có `vis < 0,05` hoặc diện tích `< 200 px`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Tiếp tục lặp bối cảnh **bên trong đường hầm kín** (giống ảnh #08). Đuôi xe buýt #1 bị cột bê tông lớn bên trái che khuất một phần (`vis=0,86`), đầu xe ép sát tường gạch trắng bên phải, người đi bộ #3 đi bộ trong hầm — hoàn toàn phi thực tế và không có mưa vì ở trong hầm.
- Nhận xét nhãn: `bus #1` (`552×249 px`, `vis=0,86`) có box và mask cắt đúng theo mép cột bê tông che khuất; `person #3` (`44×137 px`, `vis=1,00`) bám sát tốt; 19 đối tượng `null`. Dù nhãn tự sinh chính xác về mặt hình học, ảnh sai bối cảnh S-01.
- Cần cải thiện kịch bản: Loại bỏ hoàn toàn khu vực đường hầm khỏi danh sách spawn của kịch bản người băng qua đường đêm mưa.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường hẹp dưới cầu vượt thép gỉ sét, có ghế công viên bên trái và cửa kính tòa nhà bên phải. Xe buýt #1 nằm gần camera (`683×282 px`), bánh trước leo lên vỉa hè phải sát cửa hàng, chắn trọn lòng đường; người đi bộ #3 đi ngang phía trước, đường vắng và thiếu hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0,98`) và `person #3` (`49×153 px`, `vis=1,00`) có box/mask chuẩn xác, không thiếu nhãn; 1 đối tượng `null`.
- Cần cải thiện kịch bản: Đặt xe buýt theo chiều dọc làn đường hẹp thay vì nằm ngang leo vỉa hè, đồng thời thêm người đi bộ ngồi/đứng gần ghế công viên bên trái để cảnh tự nhiên hơn.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: **Lỗi nghiêm trọng nhất cả lô** — trong đường hầm kín, một cột bê tông chống trần khổng lồ **đâm xuyên cắt đôi thân xe buýt #1**, còn người đi bộ #3 đứng sát ngay trước mặt cột bê tông đó. Cảnh tối, không có mưa và hoàn toàn phi vật lý.
- Nhận xét nhãn: Dù mask của `bus #1` (`628×274 px`, `vis=0,66`) tách đúng hai mảnh trái/phải quanh cột bê tông và `person #3` (`53×150 px`, `vis=1,00`) khớp sát, **ảnh này cần loại bỏ hoàn toàn** khỏi tập huấn luyện vì hình học xe buýt bị cột đâm xuyên gây học sai đặc trưng.
- Cần cải thiện kịch bản: Loại bỏ khu vực đường hầm và bổ sung kiểm tra giao cắt bounding box 3D của xe buýt với toàn bộ vật thể tĩnh (cột, tường, cây) trước khi ghi nhận frame.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: **Một trong những khung hình hợp lý nhất lô** — có vạch kẻ người đi bộ qua đường (`zebra crosswalk`) rõ ràng ngay tiền cảnh, người đi bộ #3 bước trên vạch sang đường, có ô tô con `car #6` ló đầu bật đèn pha từ phía sau đầu xe buýt bên phải. Tuy nhiên xe buýt vẫn đỗ hơi gần vạch và chưa thấy rõ vệt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0,99`), `person #3` (`33×117 px`, `vis=1,00`) và `car #6` (`57×36 px`, `vis=0,46`) có box/mask bám rất sát và giá trị huấn luyện cao. Riêng `car #2` (`3×3 px`, `vis=0,00`, chỉ 7 pixel) là một chấm siêu nhỏ dưới bánh sau xe buýt — **cần lọc bỏ ngay**.
- Cần cải thiện kịch bản: Ưu tiên chọn các giao lộ có vạch qua đường như ảnh này, thêm hiệu ứng mưa rơi rõ hơn và lọc tự động mọi nhãn `vis < 0,10` hoặc kích thước `< 20×20 px`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường dưới cầu vượt (trùng tuyến với ảnh #20), xe buýt #1 chắn ngang hai làn với bánh trước leo nhẹ mép vỉa hè phải, người đi bộ #3 quay sang trái ở giữa xe. Phía rất xa bên trái dưới gầm cầu có một chấm sáng nhỏ của xe con (`car #4`). Mặt đường lộ vân ô vuông, thiếu hạt mưa.
- Nhận xét nhãn: `bus #1` (`654×279 px`, `vis=0,99`) và `person #3` (`48×146 px`, `vis=1,00`) bám sát tốt. Riêng `car #4` (`9×4 px`, `vis=1,00`, 27 pixel) ở quá xa và nhỏ hơn nhiều so với ngưỡng thực dụng `20×20 px` (nhìn bằng mắt thường gần như không phân biệt được là ô tô) — nên **lọc bỏ** khi huấn luyện detector chuẩn.
- Cần cải thiện kịch bản: Thêm ngưỡng lọc kích thước tối thiểu (`min(w, h) >= 12 px` hoặc diện tích `>= 200 px`) song song với ngưỡng `visibility`, và bố trí xe phụ ở khoảng cách gần hơn (15–35 m).

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cảnh rất tối tại dốc cửa hầm/đường chui kẹp giữa hai bức tường bê tông cao; mảng tường tối bên trái che mất khoảng 20% đuôi xe buýt #1 (`vis=0,80`), đầu xe gần chạm tường phải, người đi bộ #3 đứng sát chân tường tối. Kịch bản người đi bộ băng ngang cửa hầm xe cơ giới phi thực tế.
- Nhận xét nhãn: `bus #1` (`492×243 px`, `vis=0,80`) và `person #3` (`29×131 px`, `vis=1,00`) có box/mask khớp đúng phần nhìn thấy, không thiếu nhãn (12 `null`).
- Cần cải thiện kịch bản: Loại bỏ các đoạn đường dốc cửa hầm kín khỏi danh sách điểm sinh kịch bản và tăng cường đèn đường hoặc đèn pha xe ego để cải thiện độ tương phản ban đêm.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Khu chung cư có dãy gara bên phải (lặp tuyến với ảnh #12); xe buýt #1 chắn ngang vạch vàng đôi. Điểm cộng đáng chú ý là có **2 người đi bộ khác nhau**: `person #3` đi ngang trước đầu xe buýt và `person #29` mặc áo sơ mi kẻ đứng trên vỉa hè bên phải gần cửa tòa nhà. Đường vẫn thiếu xe phụ và chưa thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`670×274 px`, `vis=0,98`), `person #3` (`53×152 px`, `vis=1,00`) và `person #29` (`40×92 px`, `vis=1,00`, `2.046 px`) đều có box và mask bám sát chính xác, không bỏ sót vật nào; lọc 35 đối tượng `null`.
- Cần cải thiện kịch bản: Duy trì mật độ từ 2–4 người đi bộ trở lên như ảnh này, nhưng sắp xếp ít nhất 1 người bước ra từ phía sau xe buýt và đặt xe buýt theo chiều dọc làn đường.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ có đèn tín hiệu vàng/đỏ, dải phân cách bên trái; gương chiếu hậu đầu xe buýt #1 gần như chạm sát trụ cột đèn trắng trên vỉa hè phải. Người đi bộ #3 bước sang phải trước bánh sau xe buýt; giao lộ vắng xe khác và không có hiệu ứng mưa rơi.
- Nhận xét nhãn: `bus #1` (`598×245 px`, `vis=0,98`) và `person #3` (`40×131 px`, `vis=1,00`) có box/mask khớp rất sát, sạch, không thiếu nhãn; 10 đối tượng `null`.
- Cần cải thiện kịch bản: Kiểm tra khoảng cách tới cột đèn/biển báo bên lề phải, bổ sung xe cộ lưu thông qua ngã tư và tăng hiệu ứng mưa rơi kèm phản xạ đèn tín hiệu trên mặt đường ướt.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: **Lần thứ 6 lặp lại đoạn tường chắn bê tông** (sau #02, #04, #13, #14, #15). Đầu xe buýt #1 cắm sát tường chắn phải (đèn pha rọi thẳng vào tường), đuôi xe sát dải phân cách trái, người đi bộ #3 đi trước đầu xe; không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`539×226 px`, `vis=0,98`) và `person #3` (`38×117 px`, `vis=1,00`) bám sát tốt. Tuy nhiên `car #2` (`81×11 px`, `vis=0,09`, 428 pixel) lại là một khe gầm mỏng lấp ló dưới đuôi xe buýt (chỉ thấy ánh đèn hậu đỏ phản chiếu dưới mặt đường) — cần **lọc bỏ** vì `visibility < 0,10` và thiếu đặc trưng hình dạng ô tô; ngoài ra còn 34 đối tượng `null`.
- Cần cải thiện kịch bản: Cấm lặp cùng một đoạn đường quá 2 lần trong một lô, không đặt xe buýt cắm đầu vào tường chắn và tự động lọc nhãn `car` bị che quá 90% dưới gầm xe buýt.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Bố trí xe buýt phi thực tế & lỗi xuyên vật thể (collision/clipping):** Cả **30/30 ảnh** đều chỉ dùng đúng 1 mẫu xe buýt vàng-xanh (Mitsubishi Fuso Rosa) đặt vuông góc `90°` chắn ngang trọn lòng đường. Việc spawn không kiểm tra va chạm gây ra nhiều lỗi vật lý nặng: cây mọc xuyên thân xe (#02), cột bê tông đường hầm cắt đôi thân xe (#24), đầu xe cắm sát tường chắn/trụ cầu/chậu hoa (#05, #13, #20, #30), bánh xe leo vỉa hè/bãi cỏ (#06, #09, #10, #18, #23), và 4 ảnh đặt người băng qua đường trong đường hầm kín (#08, #22, #24, #27).
  2. **Sai lệch trọng tâm kịch bản S-01 về ca che khuất, thời tiết mưa và mật độ giao thông:** Trong **30/30 ảnh**, nhân vật chính `person #3` đều lặp lại đúng 1 người mẫu nam và luôn đứng hoàn toàn phía trước xe buýt (**`visibility = 1,00` ở 30/30 ảnh**) — **0/30 ảnh** có người đi bộ ló ra từ sau xe buýt như yêu cầu kịch bản. Mật độ giao thông cực thưa (20/30 ảnh chỉ có đúng 1 xe buýt + 1 người, rất xa mức tối đa 40 xe / 20 người). Thời tiết chỉ làm bóng mặt đường, hầu như không thấy hạt mưa rơi (`rain=42`) hay sương mù (`fog=12`).
  3. **Nhiễu nhãn tự sinh ở vật thể siêu nhỏ / `visibility` cực thấp & lặp bối cảnh:** Có **7/30 ảnh** xuất hiện nhãn `car` chỉ là vệt gầm xe siêu mảnh dưới gầm xe buýt hoặc chấm quá xa (`vis = 0,00–0,09` hoặc `9×4 px` như #05, #08, #13, #21, #25, #26, #30), 1 ảnh nghi thiếu nhãn xe đỏ ở nền xa (#05), cùng 1–41 đối tượng `bbox_xywh = null` trong mỗi frame của `objects.json`. Bối cảnh Town03 lặp lại dày đặc (riêng đoạn tường chắn bê tông chiếm 6/30 ảnh: #02, #04, #13, #14, #15, #30).
- Tình huống còn thiếu:
  - **Ca che khuất người đi bộ thật sự:** Người đi bộ (đặc biệt là trẻ em, người cao tuổi, người đi xe hai bánh) bị đầu hoặc đuôi xe buýt đang đỗ che mất 30–70% cơ thể (`vis = 0,30–0,70`) rồi bất ngờ bước ra lòng đường.
  - **Điều kiện thời tiết & ánh sáng khắc nghiệt:** Mưa lớn có vệt mưa rõ, giọt nước/nhòe trên kính lái, sương mù dày, lóa đèn pha ngược chiều hoặc ngược sáng hoàng hôn/bình minh.
  - **Bối cảnh đường phố Việt Nam & giao thông đông đúc:** Đường phố giờ tan tầm có hỗn hợp xe buýt, ô tô, xe máy và nhiều người đi bộ cùng lúc; ngõ hẹp ban ngày nhiều xe đỗ hai bên che tầm nhìn; đa dạng góc nhìn và khoảng cách xe buýt (song song, góc chéo, xa 15–30 m).
- Đề xuất kịch bản cho lần chạy sau:
  - **Vị trí xe buýt & kiểm tra va chạm:** Đặt xe buýt **song song sát lề phải** (góc lệch `0°–15°` so với làn đường) thay vì chắn ngang `90°`; bật kiểm tra va chạm 3D với cây, cột, tường, vỉa hè và lọc bỏ hoàn toàn các waypoint nằm trong đường hầm (`tunnel`).
  - **Tạo đúng ca che khuất người đi bộ & đa dạng nhân vật:** Cho người đi bộ xuất phát từ **phía sau đầu/đuôi xe buýt** di chuyển cắt ngang làn xe ego, ghi chuỗi frame có `visibility` tăng dần (`0,20 → 0,50 → 0,85 → 1,00`); ngẫu nhiên hóa nhiều blueprint người đi bộ (trẻ em, phụ nữ, người mặc áo mưa/cầm ô) và đa dạng mẫu/màu xe buýt.
  - **Nâng cấp thời tiết, mật độ & bản đồ:** Tăng `precipitation` lên `65–85`, `precipitation_deposits` lên `60–80`, `fog_density` lên `25–45`; spawn xe nền tập trung quanh bán kính `50 m` quanh xe ego (thay vì rải đều toàn bản đồ Town03 khiến khung hình trống); chạy trên nhiều bản đồ (`Town01`, `Town02`, `Town05`, `Town10HD`) với nhiều `seed` và giãn khoảng cách lấy mẫu để tránh lặp cảnh.
  - **Lọc nhãn tự động sau mô phỏng:** Loại bỏ mọi đối tượng có `bbox_xywh = null`, `visibility < 0,10` hoặc kích thước box `< 20×20 px` (`visible_pixels < 200`) trước khi đóng gói tập huấn luyện; gán thêm cờ `occluded = true` cho các vật có `0,10 <= visibility < 0,80`.
