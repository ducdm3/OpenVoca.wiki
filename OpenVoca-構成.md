# 1. Mục tiêu
Mục tiêu của dự án là xây dựng một nền tảng hỗ trợ người dùng sinh sống và thích nghi tại các quốc gia sử dụng ngôn ngữ thứ hai, với mục tiêu ngắn hạn là giúp họ học ngoại ngữ một cách hiệu quả.

Trước hết, nền tảng sẽ giúp người học ghi nhớ từ vựng lâu dài thông qua kỹ thuật lặp lại ngắt quãng (spaced repetition), đồng thời cải thiện khả năng phát âm nhờ tính năng luyện nói theo phương pháp shadowing. Ứng dụng cần cung cấp các bài học được thiết kế sẵn, cho phép người dùng ôn tập bằng flashcard và nhận lịch ôn tập tối ưu nhằm nâng cao khả năng ghi nhớ.

Trong giai đoạn đầu, một prototype trên nền web sẽ được phát triển để đánh giá hiệu quả và xác định phương pháp triển khai phù hợp. Sau đó, ứng dụng sẽ được cải tiến và phát triển thành phiên bản mobile app, triển khai trên nền tảng cloud trong năm tiếp theo.

# 2. Phạm vi tính năng
Backend sẽ hỗ trợ các tính năng chính sau:
- Quản lý người dùng: Trong phạm vi prototype, hệ thống sẽ sử dụng mock data và sinh ra JWT token phục vụ cho việc xác thực và phân quyền tạm thời. Tương lai sẽ sử dụng Azure AD để quản lý đăng nhập.
- Quản lý Lesson
- Tạo Lesson:
- Học theo Lesson: Mỗi bài học có thể bao gồm nội dung giới thiệu, danh sách từ vựng hoặc câu ví dụ kèm theo giải thích. Người dùng có thể truy cập danh sách các bài học, xem chi tiết một bài học (tiêu đề, mô tả, các từ vựng/ cụm từ cần học trong bài).
- Học từ vựng & Flashcard: Mỗi từ vựng bao gồm thông tin như từ/cụm từ gốc, nghĩa, ví dụ sử dụng, và có thể có phát âm audio đính kèm. Hệ thống cung cấp tính năng flashcard – tức là hiển thị từ vựng hoặc định nghĩa luân phiên để người dùng tự kiểm tra trí nhớ. Người dùng có thể xem một mặt của flashcard (ví dụ: từ tiếng Nhật) rồi đoán nghĩa hoặc từ tương ứng (tiếng Việt), sau đó lật thẻ để kiểm tra kết quả.
- Lập lịch ôn tập (spaced repetition): Hệ thống tự động lên lịch ôn tập cho từng từ vựng đã học dựa trên thuật toán SuperMemo SM-18. Các từ mới học hoặc từ khó sẽ được lên lịch xuất hiện lại sớm hơn, trong khi những từ đã thuộc sẽ xuất hiện sau, giãn cách thời gian lâu hơn​. Điều này giúp khai thác hiệu ứng khoảng cách trong ghi nhớ, đảm bảo người dùng ôn tập đúng lúc trước khi quên​. Sau mỗi lần ôn tập một flashcard, dựa trên phản hồi của người dùng (ví dụ: ghi nhớ tốt hay quên), hệ thống sẽ tính toán lần ôn tập kế tiếp cho từ đó. Và tạo remind cho người dùng bằng email hoặc push notification qua mobile app.
- Tính năng shadowing (luyện nói): Cho phép người học luyện kỹ năng phát âm bằng cách nghe một đoạn âm thanh (từ hoặc câu mẫu) rồi thu âm giọng nói của mình nhại lại nội dung đó. Sau khi thu âm, hệ thống sẽ chuyển giọng nói thành văn bản thông qua công nghệ chuyển giọng nói thành chữ (Speech-to-Text), sau đó so sánh văn bản này với nội dung gốc để tính tỉ lệ trùng khớp. Trong phiên bản hiện tại, việc đánh giá chất lượng phát âm chủ yếu dựa vào mức độ giống nhau giữa văn bản chuyển đổi và văn bản gốc. Trong tương lai, hệ thống có thể được mở rộng để tích hợp công nghệ nhận diện và đánh giá giọng nói nâng cao, cho phép tự động phân tích và chấm điểm phát âm của người dùng một cách chính xác và chi tiết hơn.
- Quản lý tiến trình học: Lưu lại kết quả học tập của người dùng, bao gồm những bài đã học, từ vựng đã thuộc hoặc đang chờ ôn tập, số lần ôn tập và lịch ôn tập sắp tới. Người dùng có thể xem các thống kê như số từ đã học, tỷ lệ ghi nhớ, cũng như xem được biểu đồ thể hiện độ thành thạo của các lesson cũng như các từ trong lesson.
# 3. Kiến trúc tổng thể 
Trong phạm vi prototype, sẽ xây dựng theo kiến trúc client-server truyền thống chạy trên môi trường local, trong đó frontend giao tiếp với backend thông qua các API RESTful. iến trúc tổng thể gồm các thành phần chính: client, máy chủ ứng dụng (backend API), cơ sở dữ liệu, và các dịch vụ ngoài (ChatGPT, ...).
- Frontend: Vue.js 3
- Backend: python 3.13 x Flask 

![基本機能](imgs/system-desgin.png)

# 4. Cơ sở dữ liệu 

# 5. Định nghĩa API
## 5.1 

# 6. Định nghĩa Flow xử lý cho các nghiệp vụ chính
Mô tả luồng xử lý (flow) cho các nghiệp vụ chính của ứng dụng: tạo lesson, luyện tập flashcard (bao gồm việc thuật toán SM-18 cập nhật lịch ôn), và luyện nói (shadowing). Các luồng này cho thấy sự tương tác giữa người dùng, frontend, backend và các thành phần liên quan.