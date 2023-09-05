## Goal
The goal of this iteration is to add an end date to polls, improve the navigation and page layout, and add some useful methods so that viewers can query a poll using methods instead of testing attributes directly. Another goal is to externalize data for security and portability and it going to have a unit test added in this iteration as well.

## Features
1. Add an end date for voting on polls. Voting is only allowed between the start date and end date.
2. Improve navigation between pages.
3. Allow viewing results without voting.
4. Redirect to polls index if try to vote when not allowed. Show error message.
5. Redirect to polls index if someone goes to the base URL of the web site
6. Remove vote again, user can vote multiple time but only one choice.
7. Improve appearance of results page.
8. Externalize configuration settings.
9. Add docstrings to models and views.
10. Automate running tests on GitHub.

## Milestones
1. Voting Logic Enhancements
2. Navigation and Page Enhancements
3. Code Quality Improvements
4. Document Improvements

## Acceptance Criteria
1. Poll model has start and end date fields.
2. Poll model has methods to check if voting is allowed.
3. Links connect all pages.
4. User can change the choice when voted.
5. Results page visually improved.
6. Tests run on GitHub and pass all.
7. Use externalize configuration setting.

## Tasks
All tasks were recorded on the [Iteration 2](https://github.com/users/Jwizzed/projects/1/views/9).