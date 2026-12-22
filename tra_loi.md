Bài N1 – Kết quả kiểm tra
1. Bảng số đo (chế độ thiết bị 390 px)
Đo	Trước khi sửa	Sau khi sửa
Bề rộng main	960 px	351 px (90% của 390 px)
Bề rộng khung đặt lịch tính đến viền	1012 px	351 px
Mép phải khung đặt lịch (lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px	0 + 1012 = 1012 px, vượt mép 622 px	19,5 + 351 = 370,5 px, còn cách mép 19,5 px
Có phải kéo ngang mới đọc hết trang	Có	Không
font-size của h1 ở cỡ Trung bình / cỡ Lớn	30 px / 30 px	30 px / 37,5 px
2. Giải thích
Vì sao khung đặt lịch rộng 100% mà vẫn tràn? Mặc định box-sizing là content-box, nên width: 100% chỉ tính phần nội dung (960 px, bằng main); đệm 24 px và viền 2 px mỗi bên được cộng thêm thành 960 + 48 + 4 = 1012 px, và bản thân main rộng cố định 960 px cũng đã lớn hơn màn hình 390 px.
Vì sao đệm, viền giữ px vẫn ổn khi chữ lớn theo cài đặt? Đệm và viền chỉ là khoảng trống và đường kẻ, không quyết định cỡ chữ; khung không bị đặt chiều cao cố định nên tự cao thêm để chứa chữ lớn (rem), còn với border-box thì đệm, viền nằm trong bề rộng đã đặt nên không làm khung tràn ngang..
