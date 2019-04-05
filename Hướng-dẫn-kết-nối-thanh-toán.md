 1. Gọi thư viện xử lý của module wallet

```php
require_once NV_ROOTDIR . '/modules/wallet/wallet.class.php';
$wallet = new nukeviet_wallet();
```

2. Sau khi gọi ra thư viện xử lý, ta có thể thực hiện các chức năng thông qua biến `$wallet`:

* [[ Thực hiện thanh toán đơn hàng | Thực-hiện-thanh-toán-đơn-hàng ]]
* [[ Kiểm tra trạng thái thanh toán | Kiểm-tra-trạng-thái-thanh-toán ]]

### Cập nhật chủ động các đơn hàng của module kết nối

Xem hướng dẫn [[ Cập nhật chủ động các đơn hàng của module kết nối | Cập-nhật-chủ-động-các-đơn-hàng-của-module-kết-nối ]]
