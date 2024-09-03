## Goal

The objective of this iteration is to add an end date to polls, improve the navigation and page layout, and add some useful methods so that views can query a poll using methods instead of testing attributes directly.  

## Milestone  

1. Application have ending date and pending period for each polls.
2. Application allow user to navigates back and forth between pages.
3. Application passed all the test cases.

## Features  

1. Poll questions have ending date 
2. The polls displayed will be checked in Question model if it can be vote.  
3. More navigation between pages (to poll result and back to index page)

## Acceptance Criteria

1. Poll Questions List

 - The application should display a list of all available poll questions on the home page.  
 - Each poll question should be displayed with a title and a link to view its details.  

2. Poll Question Detail Page

 - When a visitor clicks on a poll question from the list, they should be taken to a detail page for that question.
 - The detail page should display the poll question and all available choices.
 - Each choice should be displayed with a radio button to allow for one selection.
 - The detail page should include a "Vote" button to submit the selected choice.


