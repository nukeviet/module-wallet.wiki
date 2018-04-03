Lưu lại ID Transaction vào CSDL

```sql
ALTER TABLE `nv4_wallet_orders` ADD `paid_id` VARCHAR(50) NOT NULL DEFAULT '' COMMENT 'ID giao dịch' AFTER `paid_status`;
```