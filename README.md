# fashion-app-project

# frontend

here first for frontend i used nginx server and i edited the 
default path of the nginx path and i repalce with my frontend and here we need change backend ips for register and login purpose 

# commands for frontend #
1: sudo su -
2: sudo yum install nginx -y
3: systemctl start nginx
4: systemctl enable nginx
5: systemctl status nginx
here after these below commands we need place our frontend code here
6: cd /usr/share/nginx/html
7: sudo nano /usr/share/nginx/html/index.html
after above commands next control+o  to save and next enter and next control+X to exit 
8: systemctl restart nginx


# backend 

here first we have to create a database for storing the details of the users who  register their names and login details all the data will be stored in database 
# commands for backend #
1: sudo su -
2: sudo yum install mariadb105 -y
3:  mysql -h database-1.cixyk4wamrw4.us-east-1.rds.amazonaws.com -P 3306 -u admin -p
4: give rds password here for example 12345prashanth
5: after entering to the database we create database and tables and after created exit from mysql database
6: sudo yum update -y
7: sudo yum install python3
8: python3-pip -y
9: pip3 install flask flask-cors pymysql werkzeug
10: pip3 install mysql-connector-python
11:  vi app.py # place your backend file here with all updated details of the the rds 
12: python3 app.py

13: ps aux | grep python  # this command used for backend is running or  not it will show to us 
14: sudo netstat -tulnp | grep 5000 #this command is for the backend is listening this port or not

15:curl -X POST http://localhost:5000/register \
-H "Content-Type: application/json" \
-d '{"username":"test","email":"test@test.com","password":"123"}' # directly user registered from server iusing post metthod

