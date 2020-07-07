Video: 40 - 42

https://www.youtube.com/watch?v=ZiFEU5C-nYw&list=PLsfLgp1K1xQ4ukX-Y7w5i76eJkApL641w&index=42

Overide hàm:

https://www.youtube.com/watch?v=cSp1De86knk&list=PLsfLgp1K1xQ4ukX-Y7w5i76eJkApL641w&index=46

Code mẫu:

https://github.com/dinhduccuong/course-javacore/tree/master/JavaOOP3

Kế thừa lại code của một class khác đã có: thừa hưởng lại hàm, biến mà class cha cho phép (private thì ko đc kế thừa vì nó là riêng tư của class đó)

Overide: viết lại tương tự hàm của class cha đã có, nhưng khác nội dung bên trong body,Mục đích ko fai khai báo thêm tên hàm mới.

super: chỉ hàm của class cha, this chỉ đến chính class của nó.

Bài tập:

1.Từ bài tập section trước. Tạo package com.trungtamjava.model chứa class: Person, Student ext Person, Teacher ext Person.
khai báo lại các thuộc tính cho từng lớp để dùng kế thừa.
overide lại các hàm input, info đã có. và bổ sung thêm thuộc tính riêng.
Tạo package com.trungtamjava.main để tạo class MainTeacher, MainStudent. Từ đó new các mảng đối tượng Teacher và Student với số lượng nhập từ bàn phím vào tương ứng.

For nhập vào các giá trị cho các đối tượng trong từng phần tử trong mảng. (gọi hàm input)

Sau khi nhập hết tất cả xong, thì For in ra các thông tin (gọi hàm info)

2.Tự phân tích và tạo lớp. nhớ tạo package chia lớp (class) Công ty có các nhân viên sau: Developer, Leader, Tester đều có thông tin co bản id, name, age . ngoài ra developer có programLanguage, tester có testTools (ví dụ: Jmeter,...) , Leader có teamSize (số thành viên kinh nghiệm)
Menu : cho phép chọn nhập và xuất thông tin của Developer, Leader, Tester.

Công ty cho phép tạo nhiều nhân viên Developer, Leader, Tester 1 lúc và nhập vào từ bàn phím. và in ra thông tin.

Developer: Tìm ra Developers có ngon ngữ lập trình là Java, và in tất nhân viên đó ra.

Leader: Tìm leader có teamSize> 10

Leader: Lương cơ bản là 10.000.000 (hằng số) viết thêm hàm bonus() trong này thì if teamSize > 10 thì system ra là LươngCoBan * 50%; else LươngCoBan * 10%
In thêm thông tin leader này trong hàm info