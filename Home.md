# Welcome to the Rangers wiki!

### Steps to run the User Service on your local machine

1.	Install Java.
https://www.java.com/en/download/help/download_options.xml#mac

2.	Apache maven setup.
http://maven.apache.org/

3.	Install MySQL.
MacOS: https://dev.mysql.com/doc/refman/5.7/en/osx-installation-pkg.html
Windows: https://dev.mysql.com/doc/refman/5.7/en/windows-installation.html
Unix: https://dev.mysql.com/doc/refman/5.7/en/binary-installation.html 

4.	Database creation.
CREATE DATABASE rentnlease;
USE rentnlease;

CREATE TABLE user (id INTEGER NOT NULL AUTO_INCREMENT, 
                   firstname VARCHAR(20) NOT NULL, 
                   lastname VARCHAR(20)  NOT NULL,
		   password VARCHAR(20) NOT NULL, 
		   email VARCHAR(30) NOT NULL,
		   phone VARCHAR(10) NOT NULL, 
		   PRIMARY KEY (ID) );

CREATE TABLE userOTP (email VARCHAR(20) NOT NULL,
                      otp INTEGER,
		      PRIMARY KEY(email));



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
