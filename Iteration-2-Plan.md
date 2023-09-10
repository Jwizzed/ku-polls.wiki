## Goal
The goal of this iteration is to add an end date to polls, improve the navigation and page layout, and add some useful methods so that viewers can query a poll using methods instead of testing attributes directly. Another goal is to externalize data for security and portability and it going to have a unit test added in this iteration as well.

## Features
1. Introduce an `end_date` attribute in the Question class to determine the voting deadline; if `end_date` is null, voting is permissible anytime post the `pub_date`, and default `pub_date` to the current date and time.
2. Implement `is_published` to verify if a question is currently or has been published and introduce `can_vote` to ascertain if voting is currently permissible for a question.
3. Redirect users accessing the base URL directly to the polls index page, offer links for users to view poll results without the need to vote, enhance inter-page navigation with intuitive links, and revamp the voting results page for a cleaner look.
4. Externalize essential configuration data from `settings.py` to a `.env` file and ensure the application functions seamlessly with the new .env configuration.
5. Develop unit tests for the `is_published` and `can_vote` methods and implement a GitHub Action to automate the running of unit tests.

## Milestones
1. Voting is only allowed during the specified start and end dates for a poll.
2. Navigation provides links between all pages.
3. Results can be viewed without voting.
4. Results page is visually improved.
5. Configuration data moved out of code into `.env` file.
6. Models and views have docstrings.
7. Tests run automatically on GitHub.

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