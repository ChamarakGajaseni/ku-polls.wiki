## Goal

Enhance the quality of the polls application by ensuring that it is production-ready. This includes implementing new functionality, automating testing via GitHub Actions, cleaning up code and documentation, and providing clear installation instructions. 

## Milestone  
 1. Automation of Testing: Use GitHub Actions to automatically run unit tests with Python 3.11, including environment setup for testing.

 2. Documentation Review: Revise all documentation, especially the README.md and create clear installation instructions in a new Installation.md file.

 3. Code Quality and Clean-up: Run flake8 to ensure clean, well-documented code.

 4. Data Fixtures: Create and include JSON data fixtures for questions, choices, votes, and users.


## Features  
 1. Poll List Expansion
 2. Automated Testing with GitHub Actions
 3. Documentation and Clean-Up
 4. Code Quality
 5. Data Fixtures (3 separated files)

## Acceptance Criteria

1. Automated Testing:

 - Unit tests automatically run in GitHub Actions using Python 3.11.
 - Environment variables are correctly set for testing (either through environment variables or a .env file).
 - A status badge is visible in README.md indicating test results.

2. Documentation:

 - README.md is concise, descriptive, and formatted correctly.
 - The "Installation" section links to a new Installation.md file with clear, tested instructions for installing and configuring the app.
 - Poll questions and choices are well-written, grammatically correct, and offer sufficient options.
3. Code Quality:

 - Code is clean and adheres to flake8 guidelines, with exceptions allowed for auto-generated files and minor issues.
4. Data Fixtures:

 - Data fixture files (polls-v4.json, votes-v4.json, and users.json) are included in the repository for use during installation.
