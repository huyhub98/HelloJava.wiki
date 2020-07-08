Video: 64 -> 68

https://www.youtube.com/watch?v=2zDf74CcevI&list=PLsfLgp1K1xQ4ukX-Y7w5i76eJkApL641w&index=67

code mẫu: master/exception

Exception là một lỗi đc bắn ra khi chạy chương trình , chúng ta cần try catch để bắt lỗi đó, và xử lý lỗi ở catch, đảm bảo chương trình vẫn chạy bình thường và không bị dừng.

Throws chỉ ra loại exception trả về, còn throw như return để trả về đối tượng exception từ 1 hàm.

Bài tập:

Viết 1 hàm như sau: Cho người dùng nhập vào 2 số x và y đọc lập từng lần.
Bắt lỗi ngoại lệ của nhập số x và số y. Ví dụ khi nhập không phải là số, nhập chữ cái, thì bị exception , lúc đó cần bắt lỗi và sys ra thông báo nhập lại số.

1.Sử dụng kết hợp vòng lặp để bắt người dùng nhập đến khi nào đúng thì thôi.

  Tính tổng 2 số nhập vào đó. rồi in ra kết quả.

  Tạo một exception của riêng mình gọi là ZeroException
2.Viết 1 hàm chia (int a, int b) trong hàm này check điều b , nếu mà b = 0 cần trả về 1 exception loại ZeroException

  Viết hàm main để gọi và test hàm chia này, khi 1 hàm mà throws exception thì ở hàm gọi nó cần fai try catch hoặc throws tiếp.

  Mục đích của throws là ném ra 1 lỗi, để cảnh báo các hàm nào sử dụng nó biết để try catch