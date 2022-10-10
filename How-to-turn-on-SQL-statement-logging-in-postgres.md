`sudo nano /var/log/postgresql/postgresql-14-main.log`

Add:  
![image](https://user-images.githubusercontent.com/3921494/194920399-f83159e0-9904-46d4-ba5c-401dedd97855.png)

`chris@2018-ck-nuc:~/github/usdr-gost$ sudo service postgresql stop`  
 `* Stopping PostgreSQL 14 database server                                                                      [ OK ]`  
`chris@2018-ck-nuc:~/github/usdr-gost$ sudo service postgresql start`  
 `* Starting PostgreSQL 14 database server                                                                      [ OK ]`  
`chris@2018-ck-nuc:~/github/usdr-gost$`

Reference: https://stackoverflow.com/questions/722221/how-to-log-postgresql-queries 
