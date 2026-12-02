# Checklist

**Mở 08:00 ngày 01/12/2026 · Đóng 12:00 ngày 02/12/2026.**

## Chuẩn bị
- [ ] Fork repo (public), clone, `pip install -r requirements.txt` — repo public và có môi trường chạy gán nhãn; GitHub báo `isFork=false`, chưa xác nhận toàn bộ requirements.
- [x] Đọc `SCENARIO.md`

## Phần 1 · CARLA (50 điểm)
- [x] Có đủ 30 mục ảnh, mỗi ảnh có Hiện trạng, Nhận xét nhãn và Cần cải thiện kịch bản.
- [ ] Nhận xét riêng theo từng ảnh, có đối chiếu S-01 — đã có đối chiếu; nhiều dòng “Nhận xét nhãn” mới nói lỗi cảnh, chưa đánh giá box/mask, độ sát và thiếu nhãn. Cần bổ sung trước khi coi đạt đầy đủ.
- [x] Tổng kết cả lô: 3 vấn đề lặp lại, tình huống còn thiếu, đề xuất lần chạy sau.

## Phần 2 · Ảnh AI (50 điểm)
- [ ] 25 ảnh trong `ai_images/`, đủ 5 mã nhóm nhưng G2 chỉ còn 1 ảnh sau khi loại 4 ảnh nhòe; cần thêm 3 ảnh G2 để đạt tối thiểu 4 ảnh/nhóm.
- [ ] Nội dung ảnh đáp ứng đầy đủ 5 kịch bản — G2 thiếu người băng qua rõ nét; G4 có ảnh đường trống; G5 có góc nhìn cao hơn dashcam. Xem `report/ai_images.md`.
- [x] Gán box `person`, `car`, `bus`; có `ai_images/boxes.xml`, đã rà soát và kiểm tra nạp lại đủ 25 ảnh.
- [x] `report/ai_images.md`: model, prompt, số ảnh sinh và giữ, lỗi thường gặp, so với CARLA.

## Nộp
- [x] Đã `git push` và kiểm tra danh sách file qua GitHub API; bản cuối cập nhật theo danh sách ảnh đã chốt.
- [x] Repo public; rà file thay đổi không thấy token/mật khẩu; chỉ giữ thông tin định danh sinh viên theo tên bài.
- [ ] Dán link repo lên LMS trước hạn — chưa thực hiện/không có bằng chứng nộp LMS; lần rà soát hiện tại sau giờ đóng bài.
