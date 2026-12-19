# Nhóm 9 — Điện và Phát thải CO2

## Đề tài và hai câu hỏi của nhóm cần hoàn thành:
* Đề tài: Phân tích mối quan hệ giữa sản xuất/tiêu thụ điện và phát thải khí nhà kính.
* Câu hỏi 1: Cơ cấu nguồn điện thay đổi ra sao trong giai đoạn:2000 - 2025?
* Câu hỏi 2: Mức phát thải trên mỗi đơn vị điện/đầu người khác nhau thế nào giữa quốc gia Việt Nam và các quốc gia ĐNA?
## Nguồn dữ liệu, ngày tải, giấy phép:
* Nguồn: Our World in Data — https://ourworldindata.org
* Link: https://github.com/owid/owid-datasets
* Ngày tải: 19/12/2026
* Giấy phép: CC BY 4.0

## Nguồn làm bài:
- Clone repo: `git clone https://github.com/phamanhdung300920088-coderso1vn/Nhom9-Dien-Va-Phat-Thai.git`
- Vào thư mục: `cd Nhom9-Dien-Va-Phat-Thai`
- Cài thư viện: `pip install pandas matplotlib seaborn`
- Chạy lần lượt:
- Câu1: `python Cau1_co_cau_nguon_dien.py`
- Câu2: `python cau2_co2_tren_dau_nguoi_trong_khu_vuc.py`

## Kết quả 
1. **Câu 1 (Cơ cấu nguồn điện Việt Nam, 2000–2025):** Quy mô sản lượng mở rộng mạnh và cơ cấu chuyển dịch từ thủy điện sang nhiệt điện hóa thạch, kèm bước đầu hình thành năng lượng tái tạo. Dẫn chứng: tổng sản lượng tăng từ 26.56 lên 309.99 TWh; than tăng từ 11.78% lên 48.14%, trong khi thủy điện giảm từ 54.78% xuống 33.02%, khí từ 16.42% xuống 6.24% và dầu từ 17.02% xuống 0.20%; cuối kỳ xuất hiện mặt trời (7.43%), gió (4.64%) và sinh khối (0.33%), hạt nhân và nguồn khác 0.00%.
2. **Câu 2 (CO₂ đầu người ASEAN-6, 2000–2025):** Phát thải bình quân đầu người của Việt Nam tăng nhanh và vượt một số nước láng giềng, nhưng vẫn ở nhóm trung bình thấp của khu vực. Dẫn chứng: tăng từ 0.70 lên 3.69 tấn CO₂/người, cao hơn Indonesia (2.88) và Philippines (1.45), nhỉnh hơn Thái Lan (3.58), nhưng thấp hơn trung bình ASEAN-6 (4.89), Malaysia (8.52) và Singapore (9.22).
3. **Tổng kết (Liên hệ điện & phát thải):** Tăng trưởng phát thải đầu người gắn chặt với đà mở rộng nhiệt điện than, còn năng lượng tái tạo mới đóng vai trò bổ sung ban đầu. Dẫn chứng: tỷ trọng điện mặt trời và gió đạt 12.07% năm 2025 nên chưa thể thay thế hoàn toàn vai trò nền tảng, cần thêm hạ tầng, lưu trữ và lộ trình chuyển dịch dài hạn.
## Mã nguồn phân tích nhanh
* Câu 1: `Cau1_co_cau_nguon_dien.py`
* Câu 2: `cau2_co2_tren_dau_nguoi_trong_khu_vuc.py`

## Biểu đồ minh hoạ 
* Câu 1:<img width="1000" height="500" alt="Figure_1" src="https://github.com/user-attachments/assets/648e20f7-b2a7-4bbd-bd76-5a251a1c3646"/>
* Câu 2:<img width="2000" height="1000" alt="co2_per_capita_vi" src="https://github.com/user-attachments/assets/5e59e984-b900-4616-8939-273be4905bce" />




## Ai làm gì, có dùng AI ở đâu?
* Phạm Anh Dũng ( leader, MSSV: 1249771): tạo nhóm hoàn thành phần README.md, add thành viên và tìm nguồn tài liệu gốc, kiểm tra lại toàn bộ file để nộp.
* Nguyễn Hải Nam ( MSSV: 1251471): tìm hiểu câu số 1 ( tìm đường link dẫn, dán file và chỉnh sửa câu hỏi 1).
* Nguyễn Hoa Liên ( MSSV: 1250871): rà soát xem biểu đồ đưa ra ý kiến sửa đổi.
* Nguyễn Minh Quân ( MSSV: 004587): tổng kết file, kiếm tra lỗi sai của code và chỉnh sửa lại bài.
* Nguyễn Mai Lê ( MSSV: 1250771): tìm hiểu câu số 2 ( tìm đường link dẫn, dán file và chỉnh sửa câu hỏi số 2).
## Có dùng AI ở đâu: Có dùng Gemini để hỗ trợ cấu trúc repo, README và xử lý dữ liệu.
  Mọi người có sử dụng Gemini để tìm hiểu về cách làm và tổng hợp lại file để hoàn thiện lên GitHub.
