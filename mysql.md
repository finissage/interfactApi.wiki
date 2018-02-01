
### DDL
**数据库定义语言** 关键字 `create`

```sql
-- 创建一个数据哭(如果不存在)
create database of not exists `test_db` default charset utf8;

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
-- insert
insert into `user_table` vlaues(null, '张三', 19); -- 添加张三 id为自增
insert into `user_table`(`user_name`, `user_age`) values ('李四', 20), ('王五', 21); -- 批量添加制定列

-- delete 
delete from `user_table` -- 清空表数据(逐行)
delete from `user_table` where id = 1; -- 删除id=1的数据

-- truncate
truncate table `user_table`; -- 清空表数据
	
-- drop 
drop table `user_table`; -- 删除表

-- update
update table `user_table` set `user_name` = '赵六' where id = 1; -- 将id为1的名称修改为赵六
update table `user_table` set `user_name` = '赵六', `user_age` = 21 where id = 1; -- 将id的名称修改为赵六，年龄修改为21	
```

### DCL
数据库控制语言 关键字 `grant`、 `remove`

### DQL
数据库查询语言 关键字 `select`


## MySql 事物
`Mysql` 事务主要是用于处理操作量大，复杂度搞得数据，比如说，在人员管理胸中。你删除一个人员。你即需要删除人员的基本资料，也要删除和该人员相关的信息，如信箱，文章等等，这样，这些数据