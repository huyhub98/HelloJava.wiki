Video:

https://www.youtube.com/watch?v=0qj15kodP5Q&list=PLsfLgp1K1xQ4ukX-Y7w5i76eJkApL641w&index=45

Code mẫu: master/JavaOOP4

Tóm tắt:

Kế thừa là quan hệ cha con. (Is A)

Giữa 2 class (đối tượng) với nhau độc lập sẽ có quan hệ has a ví dụ: Người và Nhà , Xe Cộ (không thuộc cùng loại, nhưng Người có nhiều Nhà, nhiều Xe)

Thê hiện quan hệ has a như một biến dạng tham chiếu trong Java. Cách sử dụng như các biến khác int, long...

Bài Tập:

1.Tập phân tích: Mỗi Người có các tài sản Nhà , Xe
-> Khai báo 3 class model. Person, House, Car với thuộc tính tự nghĩ. kèm các hàm input , info

-> 1 Person -> n House, n Car --> Trong House và Car phải có thuộc tính Person p để thể hiện các tài sản đó là của người nào. mặc định là null.

-> Tạo package main: MainPerson, Từ đó tạo 1 Person , và 2 House và 2 Car. Set giá trị cho thuộc tính Person trong các đối tượng House, và Car về Person

-> Bây giờ mỗi House, và Car đã có người sở hữu.

2.Mỗi person có một quốc gia . Tập phân tích model và làm tương tự bên trên. Xem thằng nào là 1, thằng nào là n. và tạo các biến, package và test qua hàm main.

3.Tập phần tích và làm. Mỗi Product thuộc về mọt Category(id, name) và một category - n product

-> Tạo package và model , input, info

-> Tạo class Main trong package main để test bằng cách tạo 1 Category object và n product object nhập vào từ bàn phím. Dùng mảng Product[]

-> for để input thong tin và set category

For khác để gọi thông tin của product và category của product đó.