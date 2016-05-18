#Service
1. path cd /usr/local/mysql
sudo support-files/mysql.server status
2. start
sudo support-files/mysql.server start
3. restart
sudo support-files/mysql.server restart
4. stop
sudo support-files/mysql.server stop
5. status
sudo support-files/mysql.server status

#主从库

##主库：
1. 查看状态 show master status
           file 和 position
##从库：
1. stop slave
2. change master to master_host = '192.168.1.1', master_user = 'test', master_port=3306, master_password='admin', 
   master_log_file = 'mysql-bin.000008', master_log_pos=55239480;
3. start slave
4. show slave status
* Slave_IO_State
* Slave_IO_Running
* Slave_SQL_Running
