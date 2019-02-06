# Welcome to the Rangers wiki!

### Steps to run the User Service on your local machine

1.	Install Java.
<br/>https://www.java.com/en/download/help/download_options.xml#mac

2.	Apache maven setup.
<br/>http://maven.apache.org/

3.	Install MySQL.
<br/>MacOS: https://dev.mysql.com/doc/refman/5.7/en/osx-installation-pkg.html
<br/>Windows: https://dev.mysql.com/doc/refman/5.7/en/windows-installation.html
<br/>Unix: https://dev.mysql.com/doc/refman/5.7/en/binary-installation.html 

4.	Database creation.
<br/>CREATE DATABASE rentnlease;
<br/>USE rentnlease;
<br/>
<br/>CREATE TABLE user <br/>(id INTEGER NOT NULL AUTO_INCREMENT, 
                   <br/>firstname VARCHAR(20) NOT NULL, 
                   <br/>lastname VARCHAR(20)  NOT NULL,
		   <br/>password VARCHAR(20) NOT NULL, 
		   <br/>email VARCHAR(30) NOT NULL,
		   <br/>phone VARCHAR(10) NOT NULL, 
		   <br/>PRIMARY KEY (ID) );
<br/><br/>CREATE TABLE userOTP <br/>(email VARCHAR(20) NOT NULL,
                      <br/>otp INTEGER,
		      <br/>PRIMARY KEY(email));

<br/>1] Send OTP request.
<br/>http://localhost:8086
   
<br/>Body :
<br/>   {
	<br/>"email" : "<email-id>"
   <br/>}
   
   <br/>Response :
   <br/>You will receive an email with OTP on given email id.
   
   
<br/>2] Validate OTP.

   <br/>http://localhost:8086/validateOTP
   
   <br/>Body :
   <br/>{
	<br/>"email" : "<email-id>",
	<br/>"otp" : <OTP-you-received-on-email>
   <br/>}
   
   <br/>Response :
   <br/>On sucess , registration request gets called.
   
<br/>3] Registration.

  <br/> http://localhost:8086/register
   
   <br/>Body :
  <br/> {
	<br/>"firstname" : "<first-name>",
	<br/>"lastname" : "<last-name>",
	<br/>"email" : "<email-id>",
	<br/>"phone" : "<contact-number>",
	<br/>"password" : "<password>"
   <br/>}
   <br/>Response:
   <br/>On success add user to 'user' table and return the same user object.
   
<br/>4] Login.

<br/>   Body :
<br/>   {
<br/>	"email" : "<email-id>",
<br/>	"password" : "<password>"
<br/>   }
<br/>   Response :
<br/>   on sucess, return all details of loggen in user.
<br/><br/>
### Steps to run the Email Notification Service on your local machine

Just make sure you have the following set of dependencies installed.

<h4>Requirements</h4>
    <br/>pip install Flask
    <br/>pip install Flask-Cors
    <br/>pip install tornado
    <br/>pip install configparser
    <br/>pip install smtplib
<h4>Command</h4>
<br/>python3 notify_user.py
<h4>POST request</h4>
    <br/>
    <br/>http://localhost:55555/
    <br/>Body :
    <br/>{
        <br/>"recipient" : "rkasture@iu.edu",
        <br/>"subject" : "RentNLease",
        <br/>"body" : "\nDear Rohan,\n XYZ person has requested a booking for so n so dates. \n Thanks & Regards,\nRentNLease Team"
    <br/>}

<br/>Response :
    <br/>Mail sent Successfully

### Steps to run the Room Notification Service on your local machine

<h4>Steps to install and setup MySql DB. </h4>

Brew install mysql. # Windows installation

CREATE DATABASE rangers;

SHOW DATATBASES;

USE rangers

CREATE TABLE rooms
    -> (
    ->   id              INT unsigned NOT NULL AUTO_INCREMENT, # Unique ID for the record
    ->   location            VARCHAR(150) NOT NULL,                # location of the room
    ->   owneremail           VARCHAR(150) NOT NULL,                # Owner of the room
    ->   guests           INT NOT NULL,                        # Number of guests in room
    ->   available           TINYINT NOT NULL,                        # Availability of the room
    ->   price           INT NOT NULL,                        # Price of the room
    ->   description           VARCHAR(150) NULL,                # Description of the room
    ->   wifi           TINYINT NOT NULL,                        # Wifi Availability of the room
    ->   microwave           TINYINT NOT NULL,                        # Microwave Availability of the room
    ->   safeCloset           TINYINT NOT NULL,                        # Safe Availability of the room
    ->   PRIMARY KEY     (id)                                  # Make the id the primary key
    -> );

SHOW TABLES;

INSERT INTO rooms (location, owneremail, guests, available, price, description, wifi, microwave, safeCloset) VALUES  ("Bloomington", "aangal@iu.edu", 3, TRUE, 200, "Nice view from balcony", TRUE, TRUE, TRUE);


select * from rooms;

ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password'

FLUSH PRIVILEGES;

<h4>To Run RoomService </h4>

Switch to RoomService branch

npm install

npm. start



### Steps to run the UI

Install npm

Git Clone

Switch to UI branch

cd Rangers/

npm install

npm start