# Setup and Installation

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


<br/><br/>

<br/> To run User Service 
<br/> git clone
<br/> git checkout UserService
<br/> Open userservice project in IDE   
<br/> OR  go inside folder 'userservice' and run commands 'mvn install' & 'mvn spring-boot:run'

### Steps to run the Email Notification Service on your local machine

Just make sure you have the following set of dependencies installed.

<h4>Requirements</h4>
    <br/>pip install Flask
    <br/>pip install Flask-Cors
    <br/>pip install tornado
    <br/>pip install configparser
<h4>Command</h4>
<br/>python3 notify_user.py
<h4>POST request</h4>
    <br/>
    <br/>http://localhost:55555/notify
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

cd rangers

npm install

npm. start



### Steps to run the UI

Git Clone

Switch to UI branch

cd Rangers/

npm install

npm start

Navigate to localhost:3000/login for startup