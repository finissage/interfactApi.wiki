
### DDL
**数据库定义语言** 关键字 `create`

```sql
-- 登录数据库
mysql -uroot -proot -h localhost -P 3306
-- -u 用户名
-- -p 密码
-- -h ip
-- -P 端口号

-- 查看当前数据库版本
status 
select version();

-- 查看所有数据库
show databases;

-- 查看数据库所有表
show tables;

-- 查看当前使用的数据库
select database();

-- 查看数据库字符集
show variables like 'character%';

-- 查看当前登录用户
select user();

-- 使用数据库
use databaseName;

-- 修改数据库字符集
set names utf8;

-- 修改mysql 访问权限
grant all privileges on 数据库名称.表名 to '登录名'@'ip' with grant option
grant all privileges on *.* to 'root'@'%' with grant option

-- drop 
drop table `user_table`; -- 删除表

-- 创建一个数据哭(如果不存在)
create database if not exists `test_db` default charset utf8;

-- 创建一个表(如果不存在)
create table if not exists `user_table`(
	`user_id` int(11) not null auto_increment primary key comment 'id',
	`user_name` varchar(20) not null unique comment '用户名',
	`user_age` int(11) comment '年龄'
)engine=innodb default charset utf8;
```

### DML
数据库操纵语言  关键字 `insert`、 `delete`、 `update`
```sql
-- 添加
insert into `user_table` vlaues(null, '张三', 19); -- 添加张三 id为自增
insert into `user_table`(`user_name`, `user_age`) 
values ('李四', 20), 
('王五', 21); -- 批量添加制定列

-- 删除表数据 
delete from `user_table` -- 清空表数据(逐行)
delete from `user_table` where id = 1; -- 删除id=1的数据

-- 清空表数据
truncate table `user_table`; -- 清空表数据
delete from 'user_table'; -- 

-- 修改
update table `user_table` set `user_name` = '赵六' where id = 1; -- 将id为1的名称修改为赵六
update table `user_table` set `user_name` = '赵六', `user_age` = 21 where id = 1; -- 将id的名称修改为赵六，年龄修改为21	

```

### DCL
数据库控制语言 关键字 `grant`、 `remove`

### DQL
数据库查询语言 关键字 `select`

### 数据库备份与恢复
```shell
# 在没有登录数据库的操作，-p 不要显示输入密码 备份前会有输入密码提示
mysqldump -uroot -p databaseName > filePath
mysqldump -uroot -p demo > /demo.sql  # 备份demo 的数据库到 跟路径下的demo.sql文件

mysqldump --not-date -uroot -p databaseName > filePath
mysqldump --not-date -uroot -p demo > /demo.sql # 备份demo 数据库结构到文件

mysqldump -uroot -p databaseName --default-character-set=字符集 > /filePath
mysqldump -uroot -p demo --default-character-set=utf8 > /demo.sql

# 恢复数据库(没有登录数据库操作)
# 登录数据库后操作
use demo; # 登录数据库
source /demo.sql # 从文件回复数据库
```

## MySql 事物
`Mysql` 事务主要是用于处理操作量大，复杂度搞得数据，比如说，在人员管理胸中。你删除一个人员。你即需要删除人员的基本资料，也要删除和该人员相关的信息，如信箱，文章等等，这样，这些数据