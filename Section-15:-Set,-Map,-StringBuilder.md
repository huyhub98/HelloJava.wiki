Video 11 -> 17

https://www.youtube.com/watch?v=7_dYTMpfnLU&list=PLsfLgp1K1xQ51TV6pCyS9yNQvstVk_le_&index=13&t=89s

Code mau: master/JavaCollection

Tom tat:

1.Set: interface chứa các phần tử không trùng lặp, dựa vào hàm equals và hascode để so sánh 2 đối tương có trùng lặp hay ko. Bthường khi new 2 object thì ko bao giờ trùng, chỉ khi overide lại hàm equal và hascode thôi.

2.Map: tương tự list, nhưng mình quản lý dạng key/value cả index và giá trị. Thích hợp dữ liệu ít và dùng tìm kiếm nhanh theo key.

3.Stringbuilder và StringBuffer dung để ghép chuỗi giống + nhưng khác ở chỗ là tạo ra 1 đối tượng và dùng hàm của nó.

Bài tập: Làm theo cấu trúc chuẩn, phân chia package rõ ràng. dùng service cho model để tạo hàm input, info.

1.class Person(id, name, age) overide hàm equals và hashcode dùng id để so sánh. (như ví dụ master)

2.Tạo một class SetExam, tạo 1 input(). trong hàm này bạn sẽ new HashSet và return về. dùng vòng lặp while(true) cho phép người dùng nhập số lượng Person bài 1 trên vào set không giới hạn đến khi chọn thoát thì thôi. return về set đó cho hàm. (tham khảo code mẫu)

Viết 1 hàm info (Set ) truyền vào set person. trong hàm này for để in ra thông tin của tất cả person nhập vào trong set.

Viết 1 hàm filter(Set ) truyền vào set person, tràm hàm này dùng for để tìm các thằng person có tuổi < 20 và in ra

Viết 1 hàm delete(Set ) truyền vào set person, tràm hàm này dùng iterator để tìm các thằng person có tên chứa chữ "A" và xoá đi (dùng hàm contain của string), sau đó gọi hàm info để in lại danh sách sau khi xoá.

Ở hàm main gọi hàm input và lấy list trả về cho vào hàm info và filter, delete

3.Map: Viết chương trình tra cứu từ điển.
Tạo class Dictionary (keyword, description, word_type) word_type là loại động từ, tính từ, danh từ.

Tạo class MainDicitonary , tạo 1 input(). trong hàm này bạn sẽ new HashMap< Dictionary > và return về. dùng vòng lặp while(true) cho phép người dùng nhập số lượng Dictionary bài 1 trên vào map không giới hạn đến khi chọn thoát thì thôi. return về map đó cho hàm. (tham khảo code mẫu)

Viết 1 hàm info (Map ) truyền vào Map dictionay. trong hàm này for để in ra thông tin của tất cả Dictionary nhập vào trong map.

Viết 1 hàm filter(Map ) truyền vào map dictionay, trong hàm cho phép người dùng nhập vào 1 từ keyword từ bàn phím và dùng map.get để tìm các thằng Diction có keyword như vậy và in thông tin dictionary đó ra, nếu ko tìm thấy thì in ko "ko tìm thấy"

Viết 1 hàm delete(Map ) truyền vào map dictionay, trong hàm cho phép người dùng nhập vào 1 từ keyword từ bàn phím và dùng map.remove để xoa các thằng Diction có keyword như vậy.

Ở hàm main gọi hàm input và lấy map trả về cho vào hàm info, filter, delete

3.Tạo hàm main và thực hành lại String , StringBuilder và StringBuffer để cộng các chuỗi lại với nhau gồm các chuỗi sau:
"Hello Trung Tâm Java"

"I am Java"

"I am joining JavaCore19"

Gộp lại thành 1 câu dài và sys out ra màn hình.

so sánh sự khác nhau 3 cách trên. (câu hỏi phỏng vấn)