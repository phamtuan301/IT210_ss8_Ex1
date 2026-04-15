(1) Lỗi lọt khoảng trắng
@NotNull chỉ kiểm tra không null, nó vẫn cho phép có khoảng trắng
(2) Không chặn request từ Postman gây lỗi 500
Controller thiếu @Valid và @BindingResult
-> Spring không trigger validation
Dữ liệu sai vẫn đi vào logic
Có thể gây:
NullPointerException
DB constraint lỗi
-> 500 Internal Server Error