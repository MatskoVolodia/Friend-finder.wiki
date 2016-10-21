## Finding perfect friend. 

Situation: I had to implement algorithm to find the most appropriate person through all database for user of my program without noticeable delay.
Task: Create stored procedure with good performance. 
Action: I created function, which finds rate of difference between user interests, and used it for every participant of system.
Results: When you select, how many friend you'd like to find - you get them almost immediately.

***

## Storing users photos.

Situation: There always are users photos in classic dating systems. So I had to implement the same, but without using big amount of memory and without noticeable delay in run-time.
Task: Find out which way of saving photos is better. 
Action: I decided to store in database only url to photos.
Results: You are not able to add incorrect url, because it will be validated in application. Although, you can lose your photo, if somehow url will become broken.

***