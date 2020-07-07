Video: 52 - 58

https://www.youtube.com/watch?v=6YjatUOyiF4&list=PLsfLgp1K1xQ4ukX-Y7w5i76eJkApL641w&index=54

Code mẫu: master/JavaOOP6

Abstract class và Interface là 2 dạng class trừa tượng trong java, tức là sinh ra để làm class mẫu, không thể new được đối tượng trực tiếp từ nó. Hay sinh ra để làm class cha.

Hàm abstract là hàm không có nội dung body, chỉ có khai báo

Interface trừu tượng hơn abstract, mục đich interface để khai báo các hàm public sẽ có trong chương trình, mà ko quan tậm đến code logic của hàm. Điều này giúp quy chuẩn hàm sẽ có.

Abstract class dùng để tạo ra 1 class mẫu model, mà chưa hoàn thiện. Để từ đó có thể extend class mẫu này ra để sử dụng và kế thừa.

Bài tập:

1.Giả sử có các model Person, Employee, Boss . Để chặn việc tạo đối tượng person thì dùng abstract cho class đó. Cũng như trong trong Person chúng ta có hàm abstract salary() vì chúng ta ko thể tính lương cho thằng Person vì nó là 1 thằng chung chung.
Trong các class kế thừa bắt buộc phải overide lại hàm abstract và in ra nội dung như sau.
++ nếu là Employee -> sys ra 5 triệu ++ nếu là Boss -> sys ra 0 triệu và lương trách nhiệm , hoa hồng.

-- Thao tác tạo class Main và hàm main để khởi chạy chương trình.

2.Kết hợp đa hình và interface (tham chieu bài mẫu MainAddress) - mô hình chia lớp clean
Tạo một package model Laptop(id, cpu, ram, vga) ko có hàm input info.
Tạo một package service:
interface LaptopService có hàm input(Laptop lt) và info (Laptop lt).

1 class impl interface trên là LaptopServiceImpl , overide lại 2 hàm trên và viết code cho 2 hàm đó nội dung.. (nó giống 2 hàm input, info đa hình viết ở section 8) . Mục đích đưa 2 hàm input và info sang một class khác, ko chung với model nữa.

Tạo package main và class Main , hàm main mình sẽ tạo 1 đối tượng laptop và tạo một đối tượng LaptopServiceImpl, sau đó gọi hàm input và info của đối tượng LaptopServiceImpl, truyền tham số đầu vào là đối tượng laptop.

3.Mô hình chia service, model và main - mô hình chia lớp clean (tham khảo bài mẫu Employee)
Tạo model: Mối Student(id, name, age) có một School(id, name) và một Address (id, street, city)

Tạo service: Tạo interface và impl cho 3 model trên tương ứng StudentService, SchoolService, AddressService, và Impl tương ứng. có 2 hàm input và info cho từng model.

Tạo main: Ở đây sẽ tạo các Student và gọi input info tương ứng.

Tạo class Main khác, tạo mảng student với số lượng từ bàn phím, và gọi input, sau đó info tương ứng với 2 vòng lặp.

In ra sinh viên có tuổi lớn nhất.