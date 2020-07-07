Video: 31 - 35

https://www.youtube.com/playlist?list=PLsfLgp1K1xQ4ukX-Y7w5i76eJkApL641w

code mẫu: https://github.com/dinhduccuong/class-javacore19/tree/master/JavaOOP1

Class là bản thiết kế dùng để tạo Object

Mục tiêu: phân biệt static và ko có static ( hàm instance của object)

Contructor để khởi tạo đối tượng

Biết cách tao đối tượng, sử dụng constructor mặc định hoặc tuỳ biến riêng

Mọi đối tượng đều có constuctor mặc định (rỗng)

Hàm set/get là một cách để gán và lấy giá trị cho biến instance thay vì trực tiếp

BÀI TẬP:

1.Tạo package com.trungtamjava.model và mô tả các đối tượng sau = class với các thuộc tính mà bạn tự định nghĩa từ thực tế. đối tượng Chair, Table, Laptop, Person với các thuọc tính tương ứng. (mỗi class nên có 3 - 5 thuộc tính tối thiểu)
Tạo 1 constuctor mặc đinh và một constructor tuỳ biến truyền vào tham số đầu vào cho các biến luôn.

Tạo các hàm set get cho biến

Tạo package com.trungtamjava.main và dung new để khởi tạo vài đối tượng từ class trên với 1 dùng constuctor rỗng, 1 dùng constructor tuỳ biến. và set các giá trị cho biến của đối tượng đó.

2.Khai báo package model và tạo 2 class Student và Teacher có những thông tin cơ bản (id, name, address) teacher có thêm facility, student có thêm major và constructor , hàm set get
Khai báo thêm hàm input và info để nhóm việc nhập thông tin vào từ bàn phím cho biến và in ra thông tin của đối tượng (Tham khảo mẫu code).

Khai báo package main và Tạo 2 class MainStudent và MainTeacher, để khai báo các đối tương Student và Teacher tương ứng và sau đó dùng hàm input, info đề cho người dùng nhập vào từ bàn phím thông tin của đối tượng đó sau đó in ra màn hình.

3.Thực hành tạo package trungtamjava.model và tạo class CourseScore(id, score, name)
Viết hàm input() để nhập thông tin vào cho đối tượng.

Viết hàm info() để in ra id, name và score. Ngoài ra in thêm sử dụng if else để làm.

++ if score < 5 sys Yếu

++ if score >= 5 và < 7: TB

++ if score >= 7 và <8 : Kha

++ if score >=8 và < 9: Gioi

++ if score >= 9: Xuất sắc

Tạo package main, và tạo đối tượng CourseScore, input va gọi info xem thôgn tin.