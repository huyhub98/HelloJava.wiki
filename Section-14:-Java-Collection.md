Video: từ 1 - 10 (Gồm list, iterator, comparator, comparable, equal & hashcode)

https://www.youtube.com/watch?v=o7wsKnINqOM&list=PLsfLgp1K1xQ51TV6pCyS9yNQvstVk_le_&index=3&t=0s

Code mẫu: master/JavaCollection

Tóm tắt:

1. 2 đối tượng Java ko thể so sánh == vì nó độc lập, mà chỉ so sánh thuộc tính của nó thôi xem có = nhau ko. ví dụ như 2 Person khác nhau nhưng bằng nhau về tuổi, giống nhau về tên.
Vì vậy equals,tostring, hascode là hàm kế thừa từ class Object (mặc định là cha mọi class trong Java) . tương tự hàm do mình tự viết kiểu input info, nó có tác dụng so sánh equal, return string toString(), hascode trả về mã số cho đối tượng.

2.List: interface chứa danh sách các phần tử thay cho mảng vì số lượng ko hạn chế, có thứ tự săp xếp khi thêm vào. Hay dùng ArrayList con của interface List trong thực tế. Hàm kế thừa interface nên giống nhau, khác nhau về cách code trong từng class con.

3.Set: interface chứa các phần tử không trùng lặp, dựa vào hàm equals và hascode để so sánh 2 đối tương có trùng lặp hay ko. Bthường khi new 2 object thì ko bao giờ trùng, chỉ khi overide lại hàm equal và hascode thôi.

4.Map: tương tự list, nhưng mình quản lý dạng key/value cả index và giá trị. Thích hợp dữ liệu ít và dùng tìm kiếm nhanh theo key.

5.Comparator và Comparable dùng để so sánh 2 đối tượng theo tiêu chí thuộc tính nào đó.

Bài tập: Làm theo cấu trúc chuẩn, phân chia package rõ ràng. dùng service cho model để tạo hàm input, info.

1.Tạo 2 đối tượng model từ class Person(id, name, age) . dùng hàm main để new 2 đối tượng trên. Sau đó chỉ ra xem 2 đối tượng đó có tuổi bằng nhau ko?. Gợi ý: thay vì if else lấy thuộc tính ra so sánh. thì có thể dùng hàm equals overide lại.

2.Tạo một class ListExam, tạo 1 input(). trong hàm này bạn sẽ new ArrayList và return về. dùng vòng lặp while(true) cho phép người dùng nhập số lượng Person bài 1 trên vào list không giới hạn đến khi chọn thoát thì thôi. return về list đó cho hàm. (tham khảo code mẫu)

Viết 1 hàm info (List ) truyền vào list person. trong hàm này for để in ra thông tin của tất cả person nhập vào trong list.

Viết 1 hàm filter(List ) truyền vào list person, tràm hàm này dùng for để tìm các thằng person có tuổi < 20 và in ra

Viết 1 hàm delete(List ) truyền vào list person, tràm hàm này dùng iterator để tìm các thằng person có tên chứa chữ "A" và xoá đi (dùng hàm contain của string), sau đó gọi hàm info để in lại danh sách sau khi xoá.

Viết hàm sortPerson(List ) truyền vào list person và dùng comparator để sắp xếp theo tuổi tăng dần và giảm dần. Mỗi lần sắp xếp xong gọi hàm info để in ra.

Ở hàm main gọi hàm input và lấy list trả về cho vào hàm info và filter, delete, sortPerson