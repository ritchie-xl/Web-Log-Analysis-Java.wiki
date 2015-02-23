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

```sql
select
dateadd(mm, datediff(mm, 0,case when ord.rb_flag = 0 then ord.insertdt when ord.rb_flag = 1 and orb.rb_bo_ordersID =0 then orb.insertdt else orb2.insertdt end), 0)
,count(distinct ord.id) as gross
,count(distinct os2.bo_ordersID) as apr
,count(distinct os3.bo_ordersID) as cb
,sum(case when isnull(os2.bo_ordersID,0)!=0 then p.amount else 0 end) as revenue
,sum(case when isnull(os3.bo_ordersID,0)!=0 then p.amount else 0 end) as cb_cost
,sum(cl.camount) as commissions
from om_key..bo_orders ord (nolock)
left join om_key..bo_orders orb (nolock) on orb.id = ord.rb_bo_OrdersID and ord.rb_bo_ordersID != 0
left join om_key..bo_orders orb2 (nolock) on orb2.id = orb.rb_bo_ordersID and orb.rb_bo_ordersID != 0
left join (select bo_ordersID from om_key..bo_orderstatus (nolock) where bo_StatusID = 3) os2 on os2.bo_ordersID = ord.id
left join (select bo_ordersID from om_key..bo_orderstatus (nolock) where bo_StatusID = 59) os3 on os3.bo_ordersID = ord.id
inner join ccp..ccp_visitor_tracking_geoip_log gl (Nolock) on gl.id = (select max(id) from ccp..ccp_visitor_Tracking_geoip_log (nolock) where clientIP = ord.clientIP)
inner join om_key..bo_payment p (nolock) on p.id = (select max(id) FROM om_key..bo_payment (nolock) WHERE isnull(isduplicate, 0) = 0 and bo_ordersID = ord.id)
left join (select bo_ordersID,sum(amount) as camount from ccp..ccp_commissions_ledger (nolock) group by bo_ordersID) cl on cl.bo_ordersID = ord.id
where-- ord.insertdt between '9-1-2014' and '10-1-2014'
org = 'Ubiquity Server Solutions Dallas'
--and isp = 'HugeServer Networks, LLC'
group by
dateadd(mm, datediff(mm, 0,case when ord.rb_flag = 0 then ord.insertdt when ord.rb_flag = 1 and orb.rb_bo_ordersID =0 then orb.insertdt else orb2.insertdt end), 0)
order by 1 asc
```