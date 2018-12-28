### Chức năng phân quyền

```sql

```

### Thay đổi Enginee của các bảng dữ liệu 

```sql
ALTER TABLE `nv4_wallet_epay_log` ENGINE = INNODB;
ALTER TABLE `nv4_wallet_exchange` ENGINE = INNODB;
ALTER TABLE `nv4_wallet_exchange_log` ENGINE = INNODB;
ALTER TABLE `nv4_wallet_money` ENGINE = INNODB;
ALTER TABLE `nv4_wallet_money_sys` ENGINE = INNODB;
ALTER TABLE `nv4_wallet_payment` ENGINE = INNODB;
ALTER TABLE `nv4_wallet_payment_discount` ENGINE = INNODB;
ALTER TABLE `nv4_wallet_smslog` ENGINE = INNODB;
ALTER TABLE `nv4_wallet_transaction` DROP INDEX `customer_name`, ADD INDEX `customer_name` (`customer_name`(191)) USING BTREE;
ALTER TABLE `nv4_wallet_transaction` DROP INDEX `customer_email`, ADD INDEX `customer_email` (`customer_email`(191)) USING BTREE;
ALTER TABLE `nv4_wallet_transaction` ENGINE = INNODB;
ALTER TABLE `nv4_wallet_orders` ENGINE = INNODB;
```