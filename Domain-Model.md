## Iteration 1 Domain Model

![ku-polls_Diagram](https://github.com/user-attachments/assets/f9c74d00-4caa-4553-a549-b67ba5730376)

This model show relationships between two models, Question and Choice.  
The Choice class is a response to Question class.  
Each Question can have more than one Choice.  

## Iteration 3 Domain Model

![Iter3 drawio](https://github.com/user-attachments/assets/d0bc780d-e5d6-4b4f-9938-acf34e6df725)

- Question: Represents the poll question
   - question stored the question text and is used by choice 
- Choice: Represents options of one question
   - each choice is a response to a question and stored multiple votes
- Vote: Represents user's voted choice 
   - each vote is associated to a choice and was made by a user
- User: Represents user who can vote once per question
   - each vote is made by a user

## Python Code for Counting Votes:

