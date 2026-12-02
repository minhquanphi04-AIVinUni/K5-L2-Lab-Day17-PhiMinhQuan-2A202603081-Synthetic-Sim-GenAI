# Ảnh sinh bằng AI

## Model, công cụ và cách sinh

Theo xác nhận của người thực hiện, ảnh được sinh đúng đoạn mã trong `GUIDE.md`: dùng `StableDiffusionPipeline` của Diffusers, model `stable-diffusion-v1-5/stable-diffusion-v1-5`, `torch.float16`, chạy CUDA theo hướng dẫn Colab T4. Mỗi prompt sinh 5 ảnh kích thước 768×432 px. Đoạn mã không đặt seed; không lưu seed và phiên bản thư viện nên không đảm bảo tái tạo chính xác từng ảnh.

- Lần sinh đầu theo GUIDE: **25 ảnh**; ban đầu giữ 24 ảnh. Trong lúc hoàn thiện, người thực hiện bổ sung **5 ảnh G1**, đưa tổng ảnh quan sát được lên 29. Tính cả ảnh bị loại trước đó là ít nhất 30 ảnh; không có nhật ký để xác định các lần sinh thử khác.
- Bộ nộp cuối giữ **25 ảnh**: G1 = 9, G2 = 1, G3 = 5, G4 = 5, G5 = 5.
- Đã xóa `g2_00.png`–`g2_03.png` theo yêu cầu vì mất nét mạnh, không có đối tượng đủ rõ. Một ảnh G1 của lần đầu đã bị loại trước lúc rà soát; tên `g1_00.png` hiện thuộc ảnh bổ sung mới, không phải ảnh bị loại ban đầu.
- 5 ảnh bổ sung được nhận dưới dạng PNG; không có metadata model/prompt riêng. Thông tin model và prompt bên dưới được người thực hiện xác nhận cho lần chạy theo GUIDE; chưa có log riêng cho lô bổ sung.
- Model sinh ảnh ở trên khác với model hỗ trợ gán nhãn: **YOLOv7 ONNX** (`onnx-wongkinyiu-yolov7`) đã triển khai trong `cvat-day2`.

## Prompt đã dùng

| Nhóm | Prompt lần đầu | Sinh lần đầu / giữ cuối |
|---|---|---|
| G1 | `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` | 5 (+5 bổ sung) / 9 |
| G2 | `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` | 5 / 1 |
| G3 | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` | 5 / 5 |
| G4 | `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside` | 5 / 5 |
| G5 | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` | 5 / 5 |

## Gán nhãn

Danh sách cuối được người thực hiện xác nhận sau khi bổ sung, đổi tên G1 và yêu cầu loại ảnh nhòe. Đối chiếu ảnh bằng SHA-256 để nhãn theo đúng nội dung khi đổi tên. Gọi model YOLOv7 cục bộ với ngưỡng confidence 0,20 để lấy đề xuất, sau đó xem từng ảnh, bỏ dự đoán trùng/sai, bổ sung đối tượng bị bỏ sót, sửa lớp và phần nhìn thấy. Chỉ giữ `person`, `car`, `bus`; `truck` được quy về `car`, xe van thuộc `car`. Không gán box xe máy/xe đạp; chỉ gán người trên xe. Bỏ box có chiều rộng hoặc chiều cao dưới 20 px. Dùng `occluded=1` khi đối tượng bị vật khác che, không dùng riêng sương mù/nhòe làm lý do đánh dấu che khuất. Vật chạm mép ảnh được ghi `truncated`.

Nhãn lưu ở `ai_images/boxes.xml`, định dạng CVAT for images 1.1, task `Day17-ai-images`. Đã kiểm tra bằng parser của bài và nạp lại bằng `scripts/label_ai.py --resume ai_images/boxes.xml`. Đây là nhãn hỗ trợ bởi model và đã được rà soát trực quan, không phải ground truth được kiểm định độc lập.

| Ảnh | person | car | bus |
|---|---:|---:|---:|
| g1_00.png | 2 | 0 | 1 |
| g1_02.png | 1 | 2 | 1 |
| g1_03.png | 1 | 0 | 2 |
| g1_04.png | 1 | 1 | 2 |
| g1_05.png | 2 | 0 | 1 |
| g1_06.png | 3 | 0 | 1 |
| g1_07.png | 1 | 1 | 1 |
| g1_08.png | 1 | 0 | 2 |
| g1_09.png | 1 | 0 | 1 |
| g2_04.png | 0 | 2 | 0 |
| g3_00.png | 1 | 6 | 0 |
| g3_01.png | 3 | 6 | 0 |
| g3_02.png | 5 | 1 | 0 |
| g3_03.png | 3 | 1 | 0 |
| g3_04.png | 2 | 5 | 0 |
| g4_00.png | 0 | 1 | 1 |
| g4_01.png | 0 | 0 | 0 |
| g4_02.png | 0 | 3 | 0 |
| g4_03.png | 0 | 2 | 0 |
| g4_04.png | 0 | 0 | 0 |
| g5_00.png | 6 | 29 | 1 |
| g5_01.png | 14 | 18 | 1 |
| g5_02.png | 9 | 12 | 2 |
| g5_03.png | 9 | 29 | 2 |
| g5_04.png | 7 | 24 | 1 |

Tổng: **235 box** gồm **72 person, 143 car, 20 bus**; **122 box có occluded=1**. Hai ảnh đường trống `g4_01.png`, `g4_04.png` không có box nhưng vẫn được khai báo trong XML.

## Lỗi thường gặp và mức độ đáp ứng kịch bản

- **G1:** bổ sung năm ảnh trẻ và xe buýt rõ hơn (g1_00, g1_05, g1_07–g1_09); có trẻ/người gần xe buýt nhưng đa số đứng rõ giữa đường, chưa thể hiện tốt tình huống trẻ bất ngờ ló ra từ phía khuất. Biển số, chữ trên xe và chi tiết thân xe bị méo; `g1_04` có phương tiện bên trái biến dạng.
- **G2:** mưa, ánh đèn và phản chiếu nổi bật, nhưng mất nét/bokeh quá mạnh; không có người băng qua đủ rõ. Đã loại bốn ảnh không có đối tượng đủ chắc chắn để gán. Nhóm còn một ảnh, chưa đạt số lượng tối thiểu và yêu cầu người băng qua đường; nên sinh thay bằng prompt yêu cầu nét chủ thể, tốc độ màn trập cao và người toàn thân rõ ràng.
- **G3:** ngõ, dây điện, nhà phố và xe đỗ đa dạng; một số người/xe hai bánh dính nhau, hình học tay chân và bánh xe chưa tự nhiên. Người đi bộ chưa nhiều như prompt.
- **G4:** thể hiện sương mù tốt, nhưng `g4_01`, `g4_04` chỉ có đường trống; cả nhóm thiếu người bên đường rõ ràng. Nên sinh thêm cảnh có người/xe ở cự ly gần để vẫn gán nhãn được.
- **G5:** mật độ giao thông cao nhưng nhiều xe/người bị lặp, dính hình, che khuất hoặc nhỏ dưới ngưỡng; góc nhìn thường cao hơn dashcam. Không coi mọi chấm nhỏ trong đám đông là một đối tượng có thể gán chính xác.

Bộ hiện tại có 25 ảnh và đủ 5 mã nhóm, nhưng **G2 chỉ còn 1 ảnh, thiếu 3 ảnh để đạt tối thiểu 4 ảnh/nhóm**, đồng thời chưa đạt đầy đủ nội dung kịch bản. Cần bổ sung ít nhất 3 ảnh G2 rõ nét có người băng qua đường rồi cập nhật XML; bộ lúc đó sẽ có 28 ảnh, vẫn trong giới hạn 20–30 ảnh. Chưa sinh thêm ảnh trong bước gán nhãn này.

## So sánh với CARLA

Ảnh AI bổ sung nhà phố/ngõ hẹp, dây điện, xe hai bánh, mật độ giao thông và ánh sáng phản chiếu phong phú hơn lô CARLA hiện tại. Có thể tạo nhanh các bối cảnh Việt Nam mà không phải dựng bản đồ và tài sản 3D.

CARLA kiểm soát được camera, thời tiết, vị trí và chuyển động bằng tham số, đồng thời có nhãn mô phỏng và khả năng tái chạy với seed. Ảnh AI không đảm bảo đúng vị trí trẻ so với xe buýt, góc dashcam, số người/xe hay hình học; không có nhãn vật thể tự động đáng tin cậy đi kèm. Mưa đẹp về thị giác không đồng nghĩa với dữ liệu nhận diện hữu ích nếu người/xe mất nét. Nhãn YOLOv7 cần sửa lại vì có nhầm van/bus, trùng box và bỏ sót vật bị che.
