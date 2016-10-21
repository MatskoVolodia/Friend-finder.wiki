## Finding perfect friend. 

***
* Situation: I had to implement algorithm to find the most appropriate person through all database for user of my program without noticeable delay.
* Task: Create stored procedure with good performance. 
* Action: I created function, which finds rate of difference between user interests, and used it for every participant of system.
* Results: When you select, how many friend you'd like to find - you get them almost immediately.

***

## Storing users photos.

* Situation: There always are users photos in classic dating systems. So I had to implement the same, but without using big amount of memory and without noticeable delay in run-time.
* Task: Find out which way of saving photos is better. 
* Action: I decided to store in database only url to photos.
* Results: You are not able to add incorrect url, because it will be validated in application. Although, you can lose your photo, if somehow url will become broken.

***

## Displaying current information.

* Situation: When I created questionary editing, I faced a little trouble. When you clicked 'Save' all your changes were updated in database, but main form of program were showing outdated information.
* Task: Find the way to reload information.
* Action: I decided to force user to input email and password to confirm editing, and after that main form is reopened with new information.
* Results: This problem has led to appearance of a new program feature, which is nice:) 

***

## Password encryption.

* Situation: User's passwords should be encrypted in your database, so that they won't be stolen.
* Task: Create encryptor and password validation.
* Action: I created Encryption provider in my program. Moreover my database encrypts password by its own. 
* Results: So when you sign up, provider writes your password to database in encrypted form and when you log in - it encrypts your input and compares with db-info. And about encryption in db - if someone will use my database creating some other programs, there won't be any troubles with passwords protection. 

***

## I'm Lucky - Button trouble.

* Situation: During implementation of this feature I had to make a decision: create isolated stored procedure which gives me random user, generate random id in program and then get user from db by this id OR get all users, get random of them. 
* Task: Find out which way is better and implement it.
* Action: The third option was rejected immediately because of obvious causes. Then I chose the first one. 
* Results: This feature is implemented, works fine and isn't scattered in pieces.