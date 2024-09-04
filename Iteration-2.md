## Goal

The objective of this iteration is to add an end date to polls, improve the navigation and page layout, and add some useful methods so that views can query a poll using methods instead of testing attributes directly.  

## Milestone  

1. Application have ending date and pending period for each polls.
2. Application allow user to navigates back and forth between pages.
3. Application passed all the test cases.

## Features  

1. end_date attributes for Question model so polls can have ending date 
2. Pending date for polls which will be checked in Question model if it can be vote.  
3. Navigation buttons or link between pages (to poll result and back to index page)

## Acceptance Criteria

1. Poll Questions List

 - The application should display a list of all pending available poll questions on the home page.  
 - Each poll question should be displayed with a title that link to its details and another link to its result.  

2. Poll Question Detail Page

 - The question detail page should display back to index page link.
 - The question detail page should display that question's result link.

3. Voting Functionality  

 - Visitors should be able to select one choice for a poll question and submit their vote.  
 - After submitting a vote, the visitor should be redirected to the result page for that poll question.  
 - Votes should be correctly recorded and added to the total count for the selected choice.  

4. Poll Result Page

 - The result page should display the poll question and the total number of votes for each choice.
 - The result page should also include the link that takes user back to index page.

5. Admin Interface for Poll Management

 - The admin should be able to set the publication (start) date and ending date (end) for each poll question.
 - Changes made in the admin interface should immediately reflect in the application.

6. Quality 
 - The application passed all unit tests with added is_publised and can_vote attributes.
