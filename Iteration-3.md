## Goal

The goal of Iteration 3 is to implement authentication and vote management in the polls system. This includes adding features to allow users to log in, submit votes, view their previous votes, and change them. The system will also log important events such as logins, logouts, failed logins, and vote submissions.  

## Milestone  

1. Authentication Integration: Add user authentication (login/logout) and restrict voting to authenticated users.
2. Allow authenticated users to cast and change their vote during the voting period.
3. Log critical system events such as login, logout, failed login, and vote submissions for auditing purposes..

## Features  

1. User Authentication: have visitors logged in to submit or change votes.
2. Voting System: have user vote only one choice per poll, but changeable and show the previous choice.
3. Logging: Log user's events.

## Acceptance Criteria

1. Authentication:

 - Users must authenticate before they can submit or change votes.  
 - "Login" and "Logout" links are consistently visible on all pages.  

2. Vote Handling:

 - A user can vote only once per poll and can change their vote during the voting period
 - A user’s previous vote is visible when they return to a poll they’ve already participated in.

3. Confirmation:  

 - Upon submitting a vote, the user receives a clear confirmation message indicating that their vote has been recorded. 

4. Logging:

 - Successful logins, logouts, failed logins, and vote submissions are logged with relevant details (IP address, username, poll info).


5. Task and Code Management

 - Tasks for this iteration are documented in the Task Board and Issue Tracker on GitHub.
 - Regular commits to the iteration3 branch are made, with the final iteration merged into the master branch.

6. Domain Model and Development Plan: 
 - The domain model is updated to reflect the new voting and authentication features.