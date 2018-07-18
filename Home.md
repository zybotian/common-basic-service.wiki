Welcome to the common-basic-service wiki!

## common-basic-service
A **simple** and **useful** efficiency tool for java developers
Currently, the common basic service **supported functions** as below:

* converting sql to java POJO class
* converting sql to paoding rose framework DAO class

This tool does not need to connect to database, you ONLY need paste your SQL script into the text area and click button, you will get the parsed result!

### For Example, you input:

`CREATE TABLE IF NOT EXISTS `bill` ( `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '自增主键',
 `user_id` BIGINT NOT NULL DEFAULT 0 COMMENT '用户id',
 `create_time` BIGINT NOT NULL DEFAULT 0 COMMENT '创建时间', 
 `update_time` BIGINT NOT NULL DEFAULT 0 COMMENT '更新时间', 
  PRIMARY KEY (`id`), 
  KEY `idx_bill_uid` (`user_id`) ) 
  ENGINE = InnoDB AUTO_INCREMENT = 1 DEFAULT CHARSET = utf8mb4 COLLATE utf8mb4_bin;`

### you will get:

`public class Bill { // 自增主键 private long id; // 用户id private long userId; // 创建时间 private long createTime; // 更新时间 private long updateTime; }`