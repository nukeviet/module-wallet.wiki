 1. Gọi thư viện xử lý của module wallet

```php
require_once NV_ROOTDIR . '/modules/wallet/wallet.class.php';
$wallet = new nukeviet_wallet();
```

2. Sau khi gọi ra thư viện xử lý, ta có thể thực hiện các chức năng thông qua biến `$wallet`:

2.1. Liệt kê các loại tiền tệ được phép sử dụng

```php
$listMoney = $wallet->list_money('VND');
```

Kết quả có dạng như sau:

```
array (
  'VND' => 
  array (
    'id' => 704,
    'code' => 'VND',
    'selected' => ' selected="selected"',
    'currency' => 'Vietnam Dong',
  ),
  'USD' => 
  array (
    'id' => 840,
    'code' => 'USD',
    'selected' => '',
    'currency' => 'US Dollar',
  ),
)
```

2.1