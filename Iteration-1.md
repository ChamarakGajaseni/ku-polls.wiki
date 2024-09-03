## Goal
A deployable web-application that can run on any browser displaying poll questions
with different choices that can be selected and voted by user, and the choices voted
are being count and display in the poll result page.

## Milestone  

1. Application display list of poll questions
2. Application display the detailed page of each question with choices. 
3. Application display result page for each questions with total voted amount for each choices.

## Features  

1. Display a list of poll questions with multiple choices.  
2. Visitor can select a poll question and select (“vote”) for a choice. His vote is added to the total for that choice.  
3. Visitor can see total votes for each choice in a poll.
4. Each poll has a publication date (start date) & is visible only on or after this date.
5. Poll questions and choices can be added or changed using the admin interface

## Acceptance Criteria

1. Poll Questions List

 - The application should display a list of all available poll questions on the home page.  
 - Each poll question should be displayed with a title and a link to view its details.  

2. Poll Question Detail Page

 - When a visitor clicks on a poll question from the list, they should be taken to a detail page for that question.
 - The detail page should display the poll question and all available choices.
 - Each choice should be displayed with a radio button to allow for one selection.
 - The detail page should include a "Vote" button to submit the selected choice.

3. Voting Functionality  

 - Visitors should be able to select one choice for a poll question and submit their vote.  
 - After submitting a vote, the visitor should be redirected to the result page for that poll question.  
 - Votes should be correctly recorded and added to the total count for the selected choice.  

4. Poll Result Page

 - The result page should display the poll question and the total number of votes for each choice.
 - The result page should update in real-time to reflect the latest vote counts.

5. Admin Interface for Poll Management

 - An admin interface should be provided to add, edit, or delete poll questions and choices.
 - The admin should be able to set the publication (start) date for each poll question.
 - Changes made in the admin interface should immediately reflect in the application.

6. Usability and Accessibility  
 - The application should be accessible on all modern web browsers.
