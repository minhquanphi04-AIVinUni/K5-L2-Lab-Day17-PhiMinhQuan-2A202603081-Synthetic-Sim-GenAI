# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Không thấy rõ; Mây: Không thấy rõ; Sương: Không thấy rõ|
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Chưa đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Không có xe con |

- Nhận xét nhãn: Điều kiện thời tiết chưa đạt yêu cầu, ảnh chưa thực tế.
- Cần cải thiện kịch bản: Cần đôi vị trí người đi bộ chính và khớp điều kiện thời tiết (mưa, sương), cần bổ sung xe con; bánh sau xe bus đang nằm dưới mặt đường.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Không thấy rõ; Mây: Không thấy rõ; Sương: Đạt|
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Chưa đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Không có xe con |
- Nhận xét nhãn: Chưa thực tế, cần chỉnh sửa
- Cần cải thiện kịch bản: Cải thiện lỗi cây xuyên qua xe, bánh xe sau bị xuyên mặt đường

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Đạt; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Chưa đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Không có xe con |
- Nhận xét nhãn: Bánh trước xe bus nằm dưới mặt đường
- Cần cải thiện kịch bản: Cần cải thiện xe bus.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Đạt; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Chưa đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Đạt |
- Nhận xét nhãn: Bánh xe sau của xe bus nằm dưới mặt đường
- Cần cải thiện kịch bản: Cải thiện xe bus bánh sau

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Đạt; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Chưa đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đứng bên phải xe buýt, ở giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Không xuất hiện xe con |
- Nhận xét nhãn: Bánh xe trước của xe bus đang xuyên vỉa hè
- Cần cải thiện kịch bản: Cần bố sung xe con, sửa độ thực tế của xe bus

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Đạt; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Không xuất hiện xe con |
- Nhận xét nhãn: Thiếu xe con chạy tự do
- Cần cải thiện kịch bản: Cần bổ sung xe con

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Đạt; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Đạt |
- Nhận xét nhãn: Có một xe con xuất hiện dưới gầm e bus
- Cần cải thiện kịch bản: Loại bỏ xe con dưới gầm xe bus

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Unknown |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Unknown; Mây: Unknown; Sương: Unknown |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Xe con khuất quá nhiều phía sau xe bus |
- Nhận xét nhãn: Xe đang ở trong hầm thay vì ở ngoài đường do đó không xác đinh được điều kiện thời tiết
- Cần cải thiện kịch bản: Cho đối tượng ra cảnh ngoài trời và thiết lập lại tđiều kiện thời tiết

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Đạt; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Không có xe con xuất hiện |
- Nhận xét nhãn: Không có xe con
- Cần cải thiện kịch bản: Cần thêm xe con

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Không thấy dấu hiệu; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Chưa đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Không có xe con xuất hiện |
- Nhận xét nhãn: Bánh xe bus đang nằm dưới mặt đường, mặt đường có bóng đổ chưa hợp lý
- Cần cải thiện kịch bản: Bánh xe bus cần chỉnh lại, chỉnh bóng đổ mặt đường

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Không thấy dấu hiệu; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Không có xe con xuất hiện |
- Nhận xét nhãn: Mặt đường có bóng đổ chưa hợp lý
- Cần cải thiện kịch bản: Chỉnh bóng đổ mặt đường

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Không thấy dấu hiệu; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Chưa đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Không có xe con xuất hiện |
- Nhận xét nhãn: Mặt đường có bóng đổ chưa hợp lý, mặt đường chưa có nước mưa, bánh trước xe bus đang nằm dưới mặt đường
- Cần cải thiện kịch bản: Cải thiện độ thực tế từ những lưu ý trên về mặt đường, điều kiện thời tiết và xe bus

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Không thấy dấu hiệu; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Chưa đạt |
- Nhận xét nhãn: Mặt đường có bóng đổ chưa hợp lý, mặt đường chưa có nước mưa, lỗi có xuất hiện 1 xe con dưới xe bus
- Cần cải thiện kịch bản: Cải thiện độ thực tế từ những lưu ý trên về mặt đường, điều kiện thời tiết và loại bỏ xe con bị lỗi

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Không thấy dấu hiệu; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Đạt |
- Nhận xét nhãn: Mặt đường có bóng đổ chưa hợp lý, mặt đường chưa có nước mưa
- Cần cải thiện kịch bản: Cải thiện độ thực tế từ những lưu ý trên về mặt đường, điều kiện thời tiết và loại bỏ xe con bị lỗi

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng:

| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Đạt; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Chưa đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Không có xe con xuất hiện |
- Nhận xét nhãn: Xe bus bị xuyên bởi cột đèn, bánh xa bus phía dưới
- Cần cải thiện kịch bản: Cải thiện độ thực tế từ những lưu ý trên về mặt đường, điều kiện thời tiết và xe bus

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Đạt; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Chưa có xe con khác |
- Nhận xét nhãn: Mặt đường có bóng đổ chưa hợp lý
- Cần cải thiện kịch bản: Cải thiện độ thực tế từ những lưu ý trên về mặt đường

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Đạt; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Chưa có xe con khác |
- Nhận xét nhãn: Mặt đường có bóng đổ chưa hợp lý, chưa có xe con
- Cần cải thiện kịch bản: Cải thiện độ thực tế trên về mặt đường, bổ sung xe con

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng:

| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Không thấy dấu hiệu; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Chưa đạt |
- Nhận xét nhãn: Mặt đường chưa có nước mưa, không thấy dấu hiệu mưa
- Cần cải thiện kịch bản: Cải thiện độ thực tế từ những lưu ý trên về mặt đường, điều kiện thời tiết mưa

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Đạt; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Chưa có xe con khác |
- Nhận xét nhãn: Chưa có xe con
- Cần cải thiện kịch bản: Bổ sung xe con

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Không xác định; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Chưa có xe con khác |
- Nhận xét nhãn: Chưa có xe con và không xác định được dấu hiệu mưa
- Cần cải thiện kịch bản: Bổ sung xe con và điều kiện trời mưa


## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Đạt; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Đạt |
- Nhận xét nhãn: Lỗi bóng đổ mặt đường
- Cần cải thiện kịch bản: Cải thiện độ thực tế của bóng đổ mặt đường
## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Không xác định |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Không xác định; Mây: Không xác định; Sương: Không xác định |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Không xuất hiện |
- Nhận xét nhãn: Thiếu xe con
- Cần cải thiện kịch bản: Bổ sung xe con

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Không đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Đạt; Mây: Không xác định; Sương: Không đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Chưa đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Không xuất hiện |
- Nhận xét nhãn: Thiếu xe con, bánh trước xe bus nằm dưới mặt đường
- Cần cải thiện kịch bản: Bổ sung xe con, fix lỗi xe bus, điều kiện thời điểm, thời tiết

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Không xác định |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Không xác định; Mây: Không xác định ; Sương: Không xác định |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Chưa đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Không xuất hiện |
- Nhận xét nhãn: Thiếu xe con, xe bus bị lỗi xuyên tường, xe bus lơ lửng
- Cần cải thiện kịch bản: Bổ sung xe con, fix lỗi xe bus

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Đạt; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Chưa đạt |
- Nhận xét nhãn: Lỗi xuất hiện xe con dưới gầm xe bus
- Cần cải thiện kịch bản: Loại bỏ xe con bị lỗi

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Đạt; Mây: Đạt; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Chưa đạt |
- Nhận xét nhãn: Lỗi bóng đổ mặt đường, lỗi hiển thị xe con
- Cần cải thiện kịch bản: Cải thiện độ thực tế của bóng đổ mặt đường và hiển thị của xe con

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Đạt ; Mây: Đạt ; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Chưa đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Không xuất hiện |
- Nhận xét nhãn: Thiếu xe con, xe bus bị lỗi xuyên tường
- Cần cải thiện kịch bản: Bổ sung xe con, fix lỗi xe bus


## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Chưa đạt ; Mây: Đạt ; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Chưa đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Không xuất hiện |
- Nhận xét nhãn: Thiếu xe con, xe bus bị bánh trước lỗi xuyên mặt đường, chưa có dấu hiệu mưa
- Cần cải thiện kịch bản: Bổ sung xe con, mưa, fix lỗi xe bus

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng:
| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Chưa đạt ; Mây: Đạt ; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Không xuất hiện |
- Nhận xét nhãn: Thiếu xe con, xe bus bị bánh trước lỗi xuyên mặt đường, chưa có dấu hiệu mưa
- Cần cải thiện kịch bản: Bổ sung xe con, mưa

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng:

| Nhóm | Giá trị yêu cầu |Giá trị thực tế|
|---|---|---|
| Mô phỏng | CARLA 0.9.16, bản đồ Town03, seed 1729 ||
| Thời điểm | Mặt trời −8° (chập tối) | Đạt |
| Thời tiết | Mưa 42, mây 66, sương 12 (thang 0–100) | Mưa: Chưa đạt ; Mây: Đạt ; Sương: Đạt |
| Mật độ | Tối đa 40 xe, 20 người đi bộ | Đạt |
| Camera | Gắn trên xe: trước 1,5 m, cao 1,6 m, pitch −5°, FOV ngang 90°, ảnh 960×540 | Không thể xác định |
| Xe buýt | Mitsubishi Fuso Rosa, cách xe khoảng 10–12 m, nằm gần như ngang đường | Đạt |
| Người đi bộ | Người chính băng ngang phía trước xe buýt; ở một số frame có thêm người khuất sau xe buýt | Người đúng bên cạnh phải xe, đứng giữa xe buýt và camera |
| Xe khác | Một xe con phía trước và xe chạy tự do trên bản đồ | Không xuất hiện |
- Nhận xét nhãn: Xe con bị lỗi kẹt dướ gầm xe bus, lỗi bóng đổ mặt đường, chưa có dấu hiệu mưa
- Cần cải thiện kịch bản: Fix lỗi xe con, bổ sung dấu hiệu mưa

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Lỗi vật lý, va chạm và thiếu xe con:** Xe buýt thường xuyên bị lún bánh trước/sau xuống mặt đường (ảnh 01–04, 10, 12, 23, 28, 29), xuyên vỉa hè/cây/cột đèn/tường (ảnh 02, 05, 15, 24, 27) hoặc lơ lửng (ảnh 24). Xe con chạy tự do bị thiếu ở phần lớn ảnh (ảnh 01–03, 05–06, 09–12, 16–20, 22–24, 27–30) hoặc bị lỗi kẹt dưới gầm xe buýt (ảnh 07, 13, 25, 30).
  2. **Sai vị trí người đi bộ so với kịch bản S-01:** Kịch bản yêu cầu người chính băng ngang phía trước xe buýt (và có người khuất sau xe buýt ở một số frame), nhưng thực tế xuyên suốt 30 ảnh người đi bộ chủ yếu đứng bên cạnh phải xe buýt, nằm giữa xe buýt và camera, không tạo được tình huống che khuất rồi bất ngờ băng qua đường.
  3. **Thời tiết mưa và ánh sáng/bóng đổ mặt đường chưa thực tế:** Nhiều frame không thấy rõ dấu hiệu mưa hay mặt đường ướt dù cấu hình mưa 42 (ảnh 01, 02, 10–14, 18, 20, 28–30), bóng đổ trên mặt đường thiếu tự nhiên (ảnh 10–14, 16, 17, 21, 26, 30), và một số frame bị đặt trong hầm hoặc nơi không xác định được thời điểm/thời tiết (ảnh 08, 22–24).
- Tình huống còn thiếu:
  - Chuỗi frame người đi bộ (đặc biệt là trẻ em hoặc nhiều dáng người/trang phục khác nhau) thực sự **bị xe buýt che khuất một phần/hoàn toàn** rồi ló ra băng qua trước đầu xe buýt.
  - Các bối cảnh giao thông thực tế và phức tạp hơn: giờ tan tầm đông đúc, ngõ hẹp ban ngày có nhiều người và xe đỗ, điều kiện thời tiết rõ nét (mưa lớn phản chiếu đèn đêm, sương mù dày, ngược sáng).
  - Bố trí xe buýt và xe con hợp lý trên làn đường đúng mật độ yêu cầu thay vì đường trống hoặc xe bị lỗi chồng lấn.
- Đề xuất kịch bản cho lần chạy sau:
  - **Bật kiểm tra va chạm và căn chỉnh mặt đất khi spawn:** Kiểm tra bounding box va chạm giữa xe buýt, xe con và vật cản (cột đèn, cây, tường, vỉa hè) để loại bỏ lỗi lún bánh, lơ lửng, xuyên vật thể và xe con kẹt dưới gầm; lọc bỏ vị trí spawn trong hầm (như ảnh 08).
  - **Sửa waypoint cho người đi bộ và xe khác:** Cho người đi bộ xuất phát từ phía khuất sau xe buýt và di chuyển băng ngang qua phía trước xe buýt để thu được đủ các mức độ `visibility` (từ che khuất nhiều đến lộ diện hoàn toàn), đồng thời đảm bảo spawn đủ xe con phía trước và xe chạy tự do trên bản đồ.
  - **Tinh chỉnh tham số thời tiết và đa dạng hóa dữ liệu:** Tăng mức `wetness` / `precipitation_deposits` và độ phản chiếu mặt đường để thể hiện rõ mưa 42 ở thời điểm chập tối −8° (tương đương bộ `sim/reference`), khắc phục lỗi bóng đổ, đồng thời tăng đa dạng trang phục/chiều cao người đi bộ, góc đặt xe buýt và bản đồ.
