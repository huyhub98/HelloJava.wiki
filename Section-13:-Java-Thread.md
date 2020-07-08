Video 70 - 75

https://www.youtube.com/watch?v=Bs5tciqHtCY&list=PLsfLgp1K1xQ4ukX-Y7w5i76eJkApL641w&index=73

Code: master/javathread

Thread là một luồng để chạy các code của mình. Có thể tạo nhiều luồng chạy song song các code. Hình dung giống nhiều oto chạy song song trên đường. Thread chạy sau có thể về trước. ko đoán trước được.

Đồng bộ synchronized : Có 1 hàm trong 1 đối tượng cùng lúc 2 thread khác nhau gọi, thì mình sẽ cho sếp hàng để thực thi.

Bài tập:

1.Tạo thread để ddos website dùng hàm bên dưới để gọi trong run ( 1000 lần gọi song song)
public void Dos() throws IOException { // URL url = new URL("http://qldt.utt.edu.vn/CMCSoft.IU.Web.info/login.aspx"); URL url = new URL("https://www.24h.com.vn/"); HttpURLConnection urlCon = (HttpURLConnection) url.openConnection(); for (int i = 0; i < urlCon.getHeaderFields().size(); i++) { System.out.println(urlCon.getHeaderFieldKey(i) + "=" + urlCon.getHeaderField(i)); } }

2.Có một của hàng bán vé Ticket có số lượng còn lại là 1 vé. Demo 2 Thread sync để đảm bảo chỉ 1 trong 2 thread có thể mua được vé. Chỉ cần system out ra thread nào mua đc ra màn hình console. Như bài mẫu Account.