# Enable Remote Access
```sql
CREATE USER 'newuser'@'%' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON * . * TO 'username'@'%';
GRANT ALL PRIVILEGES ON * . * TO 'username'@'localhost';
```

# Export Data using Bulk Export in Mysql

This below scrpit will export data from mysql database: databasename test, and table name messages, and the output file will go to mysqltext_message1.dat

Run time for the script was 1.6 sec for 1.2 Million records.

```sql
time mysqldump --defaults-file="."  --user=root --max_allowed_packet=1G --host=127.0.0.1 --port=3306 --default-character-set=utf8 "test" "messages" > mysqltest_messages1.dat
```

# Show users in MySQL
```sql
select use from mysql.user
```
# Add primary key to a exist table
```sql
alter table msgs add column msg_id int(10) unsigned primary key auto_increment;
```