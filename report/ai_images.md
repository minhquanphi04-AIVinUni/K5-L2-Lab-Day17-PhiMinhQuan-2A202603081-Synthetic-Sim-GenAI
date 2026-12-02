# Ảnh sinh bằng AI

## Model, công cụ và cách sinh

Theo xác nhận của người thực hiện, ảnh được sinh đúng đoạn mã trong `GUIDE.md`: dùng `StableDiffusionPipeline` của Diffusers, model `stable-diffusion-v1-5/stable-diffusion-v1-5`, `torch.float16`, chạy CUDA theo hướng dẫn Colab T4. Mỗi prompt sinh 5 ảnh kích thước 768×432 px. Đoạn mã không đặt seed; không lưu seed và phiên bản thư viện nên không đảm bảo tái tạo chính xác từng ảnh.

- Số ảnh sinh: **25** (5 nhóm × 5 ảnh).
- Số ảnh giữ trong bộ nộp: **24**; G1 có 4 ảnh, G2–G5 mỗi nhóm có 5 ảnh.
- `g1_00.png` không có trong bộ giữ lại; không có bản gốc để xác định lý do loại. Không suy đoán lỗi của ảnh đã loại.
- Model sinh ảnh ở trên khác với model hỗ trợ gán nhãn: **YOLOv7 ONNX** (`onnx-wongkinyiu-yolov7`) đã triển khai trong `cvat-day2`.

## Prompt đã dùng

| Nhóm | Prompt | Sinh / giữ |
|---|---|---|
| G1 | `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` | 5 / 4 |
| G2 | `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` | 5 / 5 |
| G3 | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` | 5 / 5 |
| G4 | `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside` | 5 / 5 |
| G5 | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` | 5 / 5 |

## Gán nhãn

Chốt danh sách 24 ảnh trước khi gán. Gọi model YOLOv7 cục bộ với ngưỡng confidence 0,20 để lấy đề xuất, sau đó xem từng ảnh, bỏ dự đoán trùng/sai, bổ sung đối tượng bị bỏ sót, sửa lớp và phần nhìn thấy. Chỉ giữ `person`, `car`, `bus`; `truck` được quy về `car`, xe van thuộc `car`. Không gán box xe máy/xe đạp; chỉ gán người trên xe. Bỏ box có chiều rộng hoặc chiều cao dưới 20 px. Dùng `occluded=1` khi đối tượng bị vật khác che, không dùng riêng sương mù/nhòe làm lý do đánh dấu che khuất. Vật chạm mép ảnh được ghi `truncated`.

Nhãn lưu ở `ai_images/boxes.xml`, định dạng CVAT for images 1.1, task `Day17-ai-images`. Đã kiểm tra bằng parser của bài và nạp lại bằng `scripts/label_ai.py --resume ai_images/boxes.xml`. Đây là nhãn hỗ trợ bởi model và đã được rà soát trực quan, không phải ground truth được kiểm định độc lập.

| Ảnh | person | car | bus | Ghi chú |
|---|---:|---:|---:|---|
| g1_01.png | 3 | 0 | 1 | Có người lái xe hai bánh và người sau cửa kính xe buýt; không thể hiện rõ trẻ ló ra sau xe. |
| g1_02.png | 1 | 2 | 1 | Trẻ ở giữa đường, xe van bị trẻ che một phần. |
| g1_03.png | 1 | 0 | 2 | Trẻ phía trước xe buýt; xe buýt xa bị che. |
| g1_04.png | 1 | 1 | 2 | Trẻ ở giữa đường; xe ở mép trái bị cắt khung. |
| g2_00.png | 0 | 0 | 0 | Nhòe mạnh, không đủ căn cứ xác định đối tượng. |
| g2_01.png | 0 | 0 | 0 | Mưa và phản chiếu rõ; không nhận diện được người băng qua. |
| g2_02.png | 0 | 0 | 0 | Vệt sáng/nhòe; loại đề xuất xe không đủ rõ. |
| g2_03.png | 0 | 0 | 0 | Góc máy thấp, mất nét mạnh; không gán vùng sáng thành vật thể. |
| g2_04.png | 0 | 2 | 0 | Hai xe đủ rõ; không thấy người băng qua rõ ràng. |
| g3_00.png | 1 | 6 | 0 | Đã rà các đối tượng đủ kích thước và phần nhìn thấy. |
| g3_01.png | 3 | 6 | 0 | Đã rà các đối tượng đủ kích thước và phần nhìn thấy. |
| g3_02.png | 5 | 1 | 0 | Đã rà các đối tượng đủ kích thước và phần nhìn thấy. |
| g3_03.png | 3 | 1 | 0 | Đã rà các đối tượng đủ kích thước và phần nhìn thấy. |
| g3_04.png | 2 | 5 | 0 | Đã rà các đối tượng đủ kích thước và phần nhìn thấy. |
| g4_00.png | 0 | 1 | 1 | Đã rà các đối tượng đủ kích thước và phần nhìn thấy. |
| g4_01.png | 0 | 0 | 0 | Đường sương mù trống, không có box. |
| g4_02.png | 0 | 3 | 0 | Đã rà các đối tượng đủ kích thước và phần nhìn thấy. |
| g4_03.png | 0 | 2 | 0 | Đã rà các đối tượng đủ kích thước và phần nhìn thấy. |
| g4_04.png | 0 | 0 | 0 | Đường sương mù trống, không có box. |
| g5_00.png | 6 | 29 | 1 | Đã rà các đối tượng đủ kích thước và phần nhìn thấy. |
| g5_01.png | 14 | 18 | 1 | Đã rà các đối tượng đủ kích thước và phần nhìn thấy. |
| g5_02.png | 9 | 12 | 2 | Đã rà các đối tượng đủ kích thước và phần nhìn thấy. |
| g5_03.png | 9 | 29 | 2 | Đã rà các đối tượng đủ kích thước và phần nhìn thấy. |
| g5_04.png | 7 | 24 | 1 | Đã rà các đối tượng đủ kích thước và phần nhìn thấy. |

Tổng: **221 box** gồm **65 person, 142 car, 14 bus**; **115 box có occluded=1**. Sáu ảnh không có box vẫn được khai báo trong XML, không bị bỏ khỏi task.

## Lỗi thường gặp và mức độ đáp ứng kịch bản

- **G1:** có trẻ/người gần xe buýt nhưng đa số đứng rõ giữa đường, chưa thể hiện tốt tình huống trẻ bất ngờ ló ra từ phía khuất. Biển số, chữ trên xe và chi tiết thân xe bị méo; `g1_04` có phương tiện bên trái biến dạng.
- **G2:** mưa, ánh đèn và phản chiếu nổi bật, nhưng mất nét/bokeh quá mạnh; không có người băng qua đủ rõ. Bốn ảnh không có đối tượng đủ chắc chắn để gán. Nhóm đạt chủ đề đêm mưa nhưng chưa đạt đầy đủ yêu cầu người băng qua đường; nên sinh thay bằng prompt yêu cầu nét chủ thể, tốc độ màn trập cao và người toàn thân rõ ràng.
- **G3:** ngõ, dây điện, nhà phố và xe đỗ đa dạng; một số người/xe hai bánh dính nhau, hình học tay chân và bánh xe chưa tự nhiên. Người đi bộ chưa nhiều như prompt.
- **G4:** thể hiện sương mù tốt, nhưng `g4_01`, `g4_04` chỉ có đường trống; cả nhóm thiếu người bên đường rõ ràng. Nên sinh thêm cảnh có người/xe ở cự ly gần để vẫn gán nhãn được.
- **G5:** mật độ giao thông cao nhưng nhiều xe/người bị lặp, dính hình, che khuất hoặc nhỏ dưới ngưỡng; góc nhìn thường cao hơn dashcam. Không coi mọi chấm nhỏ trong đám đông là một đối tượng có thể gán chính xác.

Bộ hiện tại đủ số lượng và đủ mã nhóm, nhưng **chưa đạt đầy đủ nội dung của cả 5 kịch bản**. Giữ nguyên danh sách ảnh đã chốt để XML khớp dữ liệu; các lỗi trên là hạn chế cần cải thiện ở lần sinh sau.

## So sánh với CARLA

Ảnh AI bổ sung nhà phố/ngõ hẹp, dây điện, xe hai bánh, mật độ giao thông và ánh sáng phản chiếu phong phú hơn lô CARLA hiện tại. Có thể tạo nhanh các bối cảnh Việt Nam mà không phải dựng bản đồ và tài sản 3D.

CARLA kiểm soát được camera, thời tiết, vị trí và chuyển động bằng tham số, đồng thời có nhãn mô phỏng và khả năng tái chạy với seed. Ảnh AI không đảm bảo đúng vị trí trẻ so với xe buýt, góc dashcam, số người/xe hay hình học; không có nhãn vật thể tự động đáng tin cậy đi kèm. Mưa đẹp về thị giác không đồng nghĩa với dữ liệu nhận diện hữu ích nếu người/xe mất nét. Nhãn YOLOv7 cần sửa lại vì có nhầm van/bus, trùng box và bỏ sót vật bị che.
