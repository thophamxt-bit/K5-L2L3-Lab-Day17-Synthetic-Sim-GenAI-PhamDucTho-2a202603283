# Ảnh sinh bằng AI

- **Model / công cụ:**
  - **14 ảnh đầu** (`g1_01`–`g1_05`, `g2_01`–`g2_03`, `g3_01`–`g3_03`, `g4_01`–`g4_02`, `g5_01`): sinh bằng công cụ sinh ảnh tích hợp (Gemini/Imagen, xuất chuẩn hóa `960×540` PNG).
  - **8 ảnh bổ sung** (`g2_04`, `g3_04`, `g4_03`–`g4_04`, `g5_02`–`g5_05`, sau khi lọc giữ lại 7 ảnh): sinh trên Google Colab (T4 GPU) bằng model **`stabilityai/sd-turbo`** (`num_inference_steps=4`, `guidance_scale=0.0`, kích thước `768×432` PNG).
  - **Hỗ trợ gán nhãn & kiểm tra:** Dùng `FasterRCNN_ResNet50_FPN_V2` hỗ trợ khởi tạo khung bao (`person`, `car`, `bus`, lọc `< 20×20 px`, tự động đánh dấu `occluded` / `truncated`), sau đó rà soát trực quan và xác thực lại bằng `scripts/label_ai.py --resume ai_images/boxes.xml` (chuẩn CVAT for images 1.1).

- **Prompt (ghi các prompt đã dùng):**
  - **G1 — Trẻ em xuất hiện từ sau xe buýt đang đỗ (5 ảnh: `g1_01.png`–`g1_05.png`):**
    - `dashcam photo, Vietnamese residential street in daytime, a young school child with backpack stepping out partially from behind the front of a parked blue-white city bus on the right curb, parked cars on the left`
    - `dashcam photo, Vietnamese neighborhood avenue in late afternoon, a small child emerging from behind the rear of a parked yellow-red city bus stopped at a bus stop, an oncoming sedan in the left lane`
    - `dashcam photo, overcast day on a Vietnamese suburban street, a child running out from behind a parked green-white bus on the right side of the road, two pedestrians on the sidewalk, a silver hatchback car ahead`
    - `dashcam photo, sunny morning near a Vietnamese school zone, a child partially hidden behind the corner of a parked white shuttle bus stepping onto a crosswalk, parents and cars nearby`
    - `dashcam photo, Vietnamese residential road at dusk, streetlights turning on, a child stepping out from behind a parked city bus on the right, wet asphalt, a dark SUV ahead in the left lane`
  - **G2 — Đêm mưa, người băng qua đường (4 ảnh: `g2_01.png`–`g2_04.png`):**
    - `dashcam photo, Hanoi street at night in heavy rain, visible rain streaks and wet road reflections of headlights and streetlights, a pedestrian in a raincoat crossing the road ahead, a city bus and two cars nearby`
    - `dashcam photo, Vietnamese urban intersection at night during a downpour, red traffic light reflections on wet asphalt, two pedestrians holding umbrellas crossing a crosswalk in front of a stopped sedan and a bus`
    - `dashcam photo, Ho Chi Minh City street at night in pouring rain, raindrops on windshield edges, a person walking across the wet street wearing a dark jacket, a city bus stopped on the right curb and cars in traffic`
    - `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections, cars` (`sd-turbo`)
  - **G3 — Ngõ hẹp ban ngày, nhiều người và xe đỗ (4 ảnh: `g3_01.png`–`g3_04.png`):**
    - `dashcam photo, narrow Vietnamese urban alley in daytime, cars parked tightly along the right side, two pedestrians walking along the edge of the road, tube houses and shop signs`
    - `dashcam photo, narrow Hanoi residential lane on a bright morning, a white sedan and a silver car parked on both sides leaving a tight middle passage, a person walking ahead and a motorcyclist with rider passing by`
    - `dashcam photo, narrow Vietnamese neighborhood street in afternoon shade, parked cars lining the curb, three pedestrians walking and crossing between parked cars, concrete utility poles and storefronts`
    - `dashcam photo, narrow Vietnamese alley, parked cars on both sides, people walking, daytime` (`sd-turbo`)
  - **G4 — Sương mù hoặc ngược sáng (4 ảnh: `g4_01.png`–`g4_04.png`):**
    - `dashcam photo, Vietnamese suburban road in dense morning fog, low visibility hazy atmosphere, a city bus and two cars with glowing taillights ahead, a pedestrian walking on the right roadside`
    - `dashcam photo, northern Vietnamese highway in thick white fog, misty trees on both sides, a passenger bus and a sedan emerging in the fog ahead, a person standing near the road shoulder`
    - `dashcam photo, Vietnamese urban road in dense morning fog, bus and cars ahead, person on roadside` (`sd-turbo`)
    - `dashcam photo, Vietnamese city avenue, strong low sun backlight glare, pedestrian crossing, bus and cars ahead` (`sd-turbo`)
  - **G5 — Giờ tan tầm đông đúc (4 ảnh: `g5_01.png`–`g5_04.png`):**
    - `dashcam photo, crowded Hanoi main street at evening rush hour, city bus in the right lane, multiple cars bumper-to-bumper, motorcyclists riding alongside, pedestrians waiting and crossing near a crosswalk`
    - `dashcam photo, crowded Ho Chi Minh City street at morning rush hour, buses, cars, pedestrians, motorbikes` (`sd-turbo`)
    - `dashcam photo, busy Vietnamese boulevard at dusk rush hour, glowing headlights, bus, cars, people crossing` (`sd-turbo`)
    - `dashcam photo, crowded Vietnamese commercial street at rush hour, bus stopped at curb, cars and pedestrians` (`sd-turbo`)

- **Số ảnh sinh ra:** 22 ảnh (**Số ảnh giữ lại:** 21 ảnh — loại 1 ảnh ở nhóm G5 vì góc máy quá cao giống camera giám sát trên cầu vượt thay vì góc nhìn camera hành trình trên ô tô; phân bố giữ lại: G1 = 5, G2 = 4, G3 = 4, G4 = 4, G5 = 4; tổng cộng 225 box gồm 110 `person`, 99 `car`, 16 `bus`, trong đó 123 box có `occluded="1"` sau khi lọc bỏ 13 box nhận nhầm tap-lô/nắp capo xe ego ở mép dưới).

- **Lỗi thường gặp ở ảnh AI:**
  1. **Chữ trên biển hiệu và biển số xe bị méo/vô nghĩa:** Đặc biệt rõ ở các ảnh sinh bằng `sd-turbo` (`g3_04`, `g5_02`, `g5_04`), biển quảng cáo và biển số xe tạo thành ký tự giả không đọc được.
  2. **Sai lệch góc nhìn và vạch kẻ đường phi thực tế:** Một số ảnh `sd-turbo` dễ bị nâng góc máy lên cao như camera giao thông (đã loại 1 ảnh G5) hoặc vẽ vạch kẻ đường đứt khúc lộn xộn (`g4_04`, `g5_04`).
  3. **Khó kiểm soát chính xác bố cục che khuất và số lượng đối tượng:** Dù prompt yêu cầu trẻ em bị che một phần sau góc xe buýt hoặc phải có người đi bộ ven đường trong sương mù, model đôi khi đặt trẻ đứng lộ hoàn toàn trước xe (`g1_04`), hoặc bỏ sót người đi bộ ven đường (`g4_03`, `g4_04`) và chỉ sinh xe cộ.
  4. **Biến dạng nhẹ chi tiết nhỏ ở xa:** Người đi bộ và người đi xe máy ở nền xa hoặc trong cảnh đông đúc (`g5_02`, `g5_03`) dễ bị mờ nhòe khuôn mặt, lẫn chi tiết tay/chân vào xe máy, gây khó khăn khi tách từng cá thể sát nhau lúc gán box.

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Ảnh AI hơn CARLA:**
    - **Độ chân thực thị giác và bám sát miền Việt Nam (domain realism):** Có đầy đủ nhà ống, dây điện chằng chịt, biển hiệu, xe máy dày đặc, nhiều mẫu xe buýt/ô tô, đa dạng độ tuổi và trang phục người đi bộ (trẻ em đeo cặp sách, người mặc áo mưa, cầm ô) — khắc phục hoàn toàn cảm giác "đồ họa game" và sự lặp lại đơn điệu của bản đồ Town03 trong CARLA.
    - **Hiệu ứng thời tiết và ánh sáng tự nhiên hơn:** Mưa đêm có vệt mưa, mặt đường phản chiếu ánh đèn đa sắc (`g2_01`–`g2_04`), sương mù dày làm giảm tương phản thực sự (`g4_01`–`g4_03`), không bị lỗi vật lý thô như cây hay cột bê tông đâm xuyên thân xe buýt.
    - **Tốc độ thử nghiệm kịch bản mới nhanh:** Chỉ cần đổi prompt là có thể phủ ngay 5 nhóm tình huống còn thiếu (ngõ hẹp, giờ tan tầm, sương mù, trẻ em gần xe buýt) mà không cần dựng tài sản 3D.
  - **Ảnh AI kém CARLA:**
    - **Không có nhãn tự động (ground truth):** Phải tốn công gán tay hoặc bán tự động từng box 2D (`person`, `car`, `bus`), không có sẵn instance/semantic segmentation pixel-level, độ sâu (depth), LiDAR hay chỉ số `visibility` chính xác như CARLA.
    - **Khó kiểm soát hình học và thông số camera chính xác:** Không cố định được chính xác vị trí gắn camera (cao `1,6 m`, pitch `-5°`, FOV `90°`), khoảng cách vật thể (`10–12 m`) hay tạo chuỗi khung hình liên tiếp nhất quán theo thời gian như mô phỏng 3D.
    - **Rủi ro lỗi tạo sinh (artifacts):** Dễ sinh biển hiệu chữ lỗi, vạch kẻ đường sai luật hoặc biến dạng người/xe ở xa, nên bắt buộc phải có bước kiểm duyệt và lọc ảnh thủ công trước khi đưa vào tập huấn luyện.
