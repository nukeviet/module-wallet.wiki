# Hướng dẫn thêm phần ví tiền vào các module
```
	//xóa cache trước khi lấy thông tin ví tiền
	$nv_Cache->delMod( 'wallet' );
	
	// Lấy thông tin tài khoản
	require NV_ROOTDIR . '/modules/wallet/wallet.class.php';
	$wallet = new nukeviet_wallet( );
	
	// Lấy tài khoản tiền VND
	$my_money = $wallet->my_money( $user_info['userid'] );
	
	// Cập nhật tiền vào tài khoản
	if( $wallet->update( $total_money, 'VND', $user_info['userid'], sprintf( $lang_module['pay_message'], $title_info ) ) === true )
	{
    }
```

# Hướng dẫn kết nối thanh toán wallet từ các module khác

## Bước 1: Tạo đơn hàng và chuyển hướng cho wallet thanh toán

Module cần kết nối thanh toán tạo ra đơn hàng, lưu vào CSDL để quản lý, sau đó đưa thông tin đến module wallet như sau:

- Gọi thư viện wallet để xử lý:

```php
// Kiểm tra và báo lỗi nếu không cài module wallet
if (!isset($site_mods['wallet']) or !file_exists(NV_ROOTDIR . '/modules/wallet/wallet.class.php')) {
    trigger_error('There is no support payment tool', 256);
}
// Gọi và khởi tạo wallet Class
require_once NV_ROOTDIR . '/modules/wallet/wallet.class.php';
$wallet = new nukeviet_wallet();
```

- Gửi thông tin đơn hàng sang cho wallet:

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

## Bước 2: Nhận thông tin thanh toán trả về từ wallet

Wallet sẽ trả về theo phương thức get, thêm vào hai biến

```php
$worderid = $nv_Request->get_title('worderid', 'get', '');
$wchecksum = $nv_Request->get_title('wchecksum', 'get', '');
```

URL nhận của module kết nối căn cứ vào hai biết đó để xác định là có dữ liệu trả về hay không. Trong đó:

- `$worderid` là biến $order_id ở bước trên
- `$wchecksum` là biến để kiểm tra tính toàn vẹn dữ liệu tránh trường hợp tự ý nhập url có biến `$worderid` và `$wchecksum` để giả mạo thanh toán.

URL nhận cũng gọi ra thư viện wallet nếu chưa gọi:

```php
// Kiểm tra và báo lỗi nếu không cài module wallet
if (!isset($site_mods['wallet']) or !file_exists(NV_ROOTDIR . '/modules/wallet/wallet.class.php')) {
    trigger_error('There is no support payment tool', 256);
}
// Gọi và khởi tạo wallet Class
require_once NV_ROOTDIR . '/modules/wallet/wallet.class.php';
$wallet = new nukeviet_wallet();
```

Tiếp theo lấy ra thông tin thanh toán bằng lệnh:

```php
$paid = $wallet->getOrderPaid($module_name, $worderid, $wchecksum);
```

Nếu lỗi thì `$paid` sẽ là false, khi đó thông báo lỗi thanh toán. Lỗi này là lỗi do sai `$wchecksum` hoặc không tìm thấy `$worderid`.
Nếu thành công (lấy thông tin thanh toán thành công) thì

```
$paid[0] => Trạng thái thanh toán quy chuẩn của wallet
$paid[1] => Thời điểm thực hiện thanh toán bên wallet
```

Bên module kết nối căn cứ vào giá trị `$paid[0]` để cập nhật trạng thái đơn hàng và xử lý tiếp.

Quy chuẩn của wallet về **Trạng thái thanh toán** như sau:

```
0 => Chưa thanh toán
1 => Đang chờ xử lý
2 => Đang bị tạm giữ
3 => Thất bại
4 => Thành công
```

> Chú ý: Chỉ có duy nhất một trạng thái = 4 thì giao dịch thanh toán mới hoàn toàn thành công.

# Tự động cập nhật trạng thái đơn hàng khi admin xử lý trong admin của wallet

Chức năng này chưa viết tới
