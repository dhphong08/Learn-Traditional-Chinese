# Học Phồn Thể 學

App học tiếng Trung phồn thể (chuẩn Đài Loan) cho người Việt, từ con số 0 đến trình độ TOCFL B2.

## Tính năng

- Từ vựng theo buổi học ở lớp (當代中文課程 1): hiện có Buổi 1
- 24 bài theo chủ đề sống ở Đài Loan (A1 → B2): từ vựng, ngữ pháp, mẫu câu
- Hiển thị pinyin, chú âm (ㄅㄆㄇ) và âm Hán Việt, tô màu theo thanh điệu
- Thẻ ghi nhớ với lặp lại ngắt quãng (SRS)
- Trắc nghiệm: nghĩa, chữ Hán, nghe, thanh điệu, phiên âm, dịch Trung → Việt, sắp xếp câu
- Luyện phát âm: ghi âm giọng bạn và vẽ đường cao độ để so với thanh điệu chuẩn
- Từ của tôi: tự thêm từ gặp ngoài đời vào thẻ ôn
- Đặt mục tiêu học: số phút mỗi ngày, trình độ muốn đạt và hạn hoàn thành
- Luyện viết tay trên ô 田字格
- Từ điển: mọi từ trong app đều tra được, lọc theo từ loại; từ lạ thì tra bằng AI và tự lưu lại
- Tra cứu: chú âm, thanh điệu, bộ thủ, phồn/giản, bẫy Hán Việt, từ Đài Loan và Đại lục, câu sinh tồn
- Phát âm bằng giọng đọc của trình duyệt (`zh-TW`)

## Chạy app

Chỉ là một file `index.html`, không cần cài đặt. Mở file bằng trình duyệt, hoặc xem bản online qua GitHub Pages.

## Ghi chú

- Tiến độ học được lưu trong trình duyệt (`localStorage`), nên mỗi máy có tiến độ riêng.
- Các phần dùng AI (gia sư, chấm chữ viết, AI điền thông tin từ mới, chụp ảnh hỏi, nhận dạng giọng nói) và đồng bộ tiến độ giữa các máy chỉ hoạt động khi mở app trong Claude (claude.ai). Ngoài Claude, các phần còn lại vẫn dùng bình thường.
- Luyện phát âm cần cho phép trình duyệt dùng micro.
