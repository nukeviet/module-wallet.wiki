1. Tạo đơn hàng và gửi thông tin sang wallet

```php
// Chỉ ra ID đơn hàng vào biến $order_id (giá trị này không được trùng lặp đối với một module nhất định)
$order_id = '123.345.567.ACB';
// Chỉ ra URL trả về sau khi khách hàng thanh toán trên wallet
$url_back = array(
    'op' => 'download/san-pham/Iphone-X',
    'querystr' => ''
);
// Dữ liệu trả về trong admin quản lý: Phần này tương tự như $url_admin tuy nhiên chưa viết tính năng
$url_admin = array(
    'op' => 'download_content',
    'querystr' => 'userid=123&fid=456'
);

// Xây xựng biến theo mẫu:
$data = array(
    'modname' => $module_name, // Module thanh toán
    'id' => $order_id, // ID đơn hàng
    'order_object' => 'Điện thoại', // Loại đối tượng được mua ví dụ: Ứng dụng, sản phẩm, giỏ hàng...
    'order_name' => 'Iphone X 256GB', // Tên đối tượng mua ví dụ: Iphone X 256GB, module shops...
    'money_amount' => '550000', // Giá tiền cần thanh toán
    'money_unit' => 'VND', // Đơn vị tiền tệ sử dụng ví dụ VND, USD...
    'url_back' => $url_back,
    'url_admin' => $url_admin

);
$payment_info = $wallet->getInfoPayment($data);

// Thông báo lỗi nếu có, thông tin lỗi lưu trong $payment_info['message']
if ($payment_info['status'] !== 'SUCCESS') {
    nv_exit_theme($lang_module['pay_save_error_title'], $payment_info['message'], 0);
}

// Chuyển hướng đến trang thanh toán bên wallet
nv_redirect_location($payment_info['url']);
```
