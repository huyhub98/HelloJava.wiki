Đa hình videos: 47 - 50

https://www.youtube.com/watch?v=vc-IrwoVQGw&list=PLsfLgp1K1xQ4ukX-Y7w5i76eJkApL641w&index=50&t=19s

Code mẫu: master/JavaOOP5

Đa hình: Tức là mình có thể sử dụng biến với kiểu dữ liệu của class Cha nhưng lại tham chiếu đến đối tượng con. Một đối tượng có thể được đại diện bởi chính nó, cha nó.

Cha không thể gọi hàm/thuộc tính của con khi đại diện. Khi gọi hàm và biến, thì sẽ thực thi trên đối tượng được new chứ không phải loại đại diện.

Mục đích: Sử dụng tính chất đa hình, mình có thể viết 1 hàm chung cho toàn bộ đối tượng kế thừa từ 1 class cha. Xem ví dụ minh hoạ mẫu.

Bài tập:

1.Thực hiện khai báo các model Animal, Dog, Chicken vào trong package com.trungtamjava.model. Không khai báo hàm input , info vào trong từng class nữa mà tách ra vào 1 class khác.
Tạo package main và class Main để khai báo hàm main khởi chạy. Trong class này, chúng ta dùng tính đa hình, khai báo 2 hàm input (Animal a) và info (Animal a) kết hợp các kiến thức đã học đa hình và bài mẫu. Hoàn thiện 2 hàm này.

Từ hàm main, khởi tạo các đối tượng Dog, Chicken , thực thi việc nhập và xuất info bằng cách gọi 2 hàm ở trên.

Tiếp đó tạo 1 hàm menuDog(), trong đó chúng ta khai báo một mảng Dogs với số lượng nhập từ bàn phím, thực hiện for để gọi input và 1 for để gọi info trong cùng class Main.

tạo 1 hàm menuChicken(), trong đó chúng ta khai báo một mảng Chickens với số lượng nhập từ bàn phím, thực hiện for để gọi input và 1 for để gọi info trong cùng class Main.

Trong hàm main, tạo 1 menu while(true) để người dùng chọn nhập con nào thì nhập con đó.

2.Có nhiều loại phương tiện khác nhau gồm Train, Car. Mỗi loại này đều có thông tin chung như giá vé, số ghế. Tuy vây Train có thông tin riêng là Số Toa, Car có thông tin riêng là loại xe (Taxi,bus)
Cần viết một hàm chung để print vé gôm thông tin chung là giá vé, số ghế, đối với Train có thêm sô toa, còn đối với Car có thêm loại xe.