Video: 24 -> 34

Nếu chỉ dùng MySQL thì chỉ cần xem cách kết nối đến CSDL Mysql là được, bỏ qua Oracle, và MSSQL. Và bỏ xem đến các phần tiếp theo Statement, PrepareStatement với các câu lệnh insert, update, delete, select.

https://www.youtube.com/watch?v=TmJOdmYnT5g&list=PLsfLgp1K1xQ51TV6pCyS9yNQvstVk_le_&index=26

Code mẫu: master/JavaJDBC

Tóm tắt:

Đầu tiên cần bật 1 con SQL Server (Mysql) để chạy và lưu dữ liệu

Dùng thư viện JDBC và Mysql Connector .jar để tạo kết nối và truyền dữ liệu

Tạo JDBCConnection để tạo két nối.

Sau đó có thể dùng Statement và PrepareStatement để tạo các câu lệnh SQL và gửi lên sql server (Mysql) thực thi để lấy kết quả về.

PrepareStatement sẽ hay được sử dụng.

Trong Java là quan hệ đối tượng has a nhưng ở database sql là JOIN cột.

Ở đây mình dùng MySQL để làm bài tập

Bài tập: Làm theo cấu trúc bài mẫu, chia lớp model, dao, main rõ ràng.

1. Tham khảo bài mẫu Country nhánh master làm bài sau:
Khai bao package model cho class University(id, name, address)

Khai báo package dao và tạo interface UniversityDao và UniversityDaoImpl và viết các hàm theo khuôn mẫu, thêm, sửa, xoá, tìm kiếm (CRUD)

khai báo package main, trong này sẽ chia menu và gọi theo từng chức năng nhé.

2. Tham khảo bài nâng cao quan hệ đối tượng (Trong sql là join) tham khảo bài car.
Tạo thêm một class Student(id, name, age, university) quan hệ với university . 1 sinh viên học ở 1 trường DH, và 1 trường DH có nhiều sinh viên.

Tạo lớp dao cho student và làm chức năng thêm, sửa, xoá, tìm kiếm theo tên, tim kiêm theo tuổi, tìm kiếm theo tên trường DH (join 2 bảng với nhau và where)

Viết hàm main và tạo menu để thực thi.