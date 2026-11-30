Welcome to the DDTank41-Linux wiki!

mấy nay vọc code gunny, thấy client có 1 cái pattern request file lạ vl

mỗi khi user refresh (F5) lại trang, client sẽ: random ra 1 số từ 0 -> 1, attach con số đó vào request query.

Mình hiểu mục đích của cái này là để browser/cdn không cache file, để client luôn luôn có file fresh nhất. Nhưng tại sao lại cài thế wtf, mỗi lần client load cả nghìn file nhỏ, mọi file đều không được cache, thế thì làm cdn làm quái gì 🤣 Chưa kể rất ít file được thay đổi (kiểu daily thì sẽ đổi tầm 10 file, còn 95% file còn lại giữ nguyên).

Tôi sửa lại thành thay vì random thì return ra hash của file vào 1 file manifest, thế là client cứ dựa vào hash đó mà tải, browser vừa cache được, CDN cũng cache được. Ảnh dưới là kết quả sau khi sửa.

Đang định sửa thêm là mỗi lần client sẽ load 1 batch các file, thay vì 1 file, cơ mà Claude bảo thôi, sửa thế nhiều quá :'(