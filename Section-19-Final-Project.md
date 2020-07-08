Đề bài: Thiét kế hệ thống backend shop bán hàng.

Một website công ty bán hàng cần có phân chia sản phẩm theo danh mục. Danh mục sản phẩm thì chỉ cẩn tên và id,

san phẩm thì cần phải có id, name, quantity, price, category đê biết thuộc danh mục nào.

Sản phẩm có thể được lọc theo tên, theo khoảng giá, theo danh mục (join category và = category id)

Tạo main để có thể thao tác thêm sửa xoá/tìmkieems

Đề bài 2: Nâng cao:

Tao bảng Bill(id, quantity, price, product, buyDate)
Mỗi Bill ứng vỡi một sản phẩm được mua có thêm số lương và đơn giá lúc mua. Khi tạo bill xong thì cần trừ số lượng mua của product đi.

Viêt BillDao va BillDaoImpl

Hàm main, thêm menu tạo đơn hàng. -> cho người dùng nhập vào product id cần mua và sl tương ứng. -> sau đó lấy ra product từ productDao.get để có được giá san phẩm lúc đó. new Bill với các thông tin quantity nhập vào, price = product.getPrice() và product

-> Gọi billdao và add vào database. trước khi gọi cần if để xem quantity nhập vào < prduct.getquantity hiện có mới cho thêm bill, else in ra ko đủ sl.

-> Sau đó lấy product.getQuantity - quantity nhập vào ở trên, set lại quantity cho product va gọi productDao.update để cập nhật sl mới.

-> Nâng cao: Tìm kiếm bill theo ngày mai từ bao nhiêu -> bao nhiêu . Dùng kiểu dữ liệu date trong sql. và Dùng thư viện datetime form có trong video để làm việc với ngày từ string.