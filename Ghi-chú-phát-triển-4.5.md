## Phiên bản 4.5.04

### Thêm bảng log SePay

```sql
CREATE TABLE `nv4_wallet_sepay_logs` (
  `id` int(11) UNSIGNED NOT NULL AUTO_INCREMENT COMMENT 'ID bên Sepay',
  `gateway` varchar(50) NOT NULL DEFAULT '' COMMENT 'Tên ngân hàng nhận',
  `banktime` int(11) UNSIGNED NOT NULL DEFAULT 0 COMMENT 'Thời gian giao dịch phía ngân hàng',
  `addtime` int(11) UNSIGNED NOT NULL DEFAULT 0 COMMENT 'Thời gian ghi nhận được webhooks',
  `content` varchar(255) NOT NULL DEFAULT '' COMMENT 'Nội dung giao dịch',
  `transfer_amount` double NOT NULL DEFAULT 0 COMMENT 'Số tiền giao dịch',
  `accumulated` double NOT NULL DEFAULT 0 COMMENT 'Số dư lũy kế',
  `sub_account` varchar(100) NOT NULL DEFAULT '' COMMENT 'Tài khoản phụ',
  `reference_code` varchar(100) NOT NULL DEFAULT '' COMMENT 'Mã tham chiếu của tin nhắn sms',
  `description` text NOT NULL DEFAULT '' COMMENT 'Toàn bộ nội dung tin nhắn sms',
  `status` tinyint(1) NOT NULL DEFAULT 0 COMMENT '0 sai cú pháp, 1 đúng cú pháp',
  `mapping_status` tinyint(1) NOT NULL DEFAULT 0 COMMENT '1 xử lý thành công, 0 xử lý thất bại',
  PRIMARY KEY (`id`),
  KEY `banktime` (`banktime`),
  KEY `addtime` (`addtime`),
  KEY `status` (`status`),
  KEY `mapping_status` (`mapping_status`),
  KEY `transfer_amount` (`transfer_amount`)
) ENGINE=InnoDB COMMENT='Các giao dịch chuyển tiền vào tài khoản ghi nhận qua SePay';
```