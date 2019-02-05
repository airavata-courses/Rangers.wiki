# Welcome to the Rangers wiki!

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
