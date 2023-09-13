## Goal
The primary objective of this iteration is to enhance the voting system by introducing user authentication and allowing users to view and modify their votes. The application will ensure that each authenticated user can vote only once per poll question and can view their previous votes. Additionally, users will have the ability to change and resubmit their choice during the polling period. While visitors of the website can still view the poll results, they must be authenticated to cast a vote.

## Features
1. Add a link in the navigation bar to “Login”, “Logout”, and "Register" to the polls.
2. Add authentication in order to vote. A visitor must first authenticate.
3. Unauthenticated visitors cannot vote. In this case, a poll's detail page has a link to login.
4. Each visitor is allowed only one vote per poll question.
5. A visitor can change his/her vote on a poll during the voting period, and his/her new vote replaces old vote.
6. If a user selects a poll he already voted for, the list of choices shows which choice he/she previously selected. 
7. Add an authentication page.

## Milestone
1. Implement a navigation bar with options for users to “Login”, “Logout”, and "Register".
2. Ensure that unauthenticated visitors can view poll results.
3. Prompt unauthenticated visitors with a popup to “Login” or "Register" when they attempt to vote.
4. Allow authenticated visitors to vote only once per poll question.
5. Provide authenticated visitors with the ability to change their vote during the voting period.
6. Display the previously selected choice when an authenticated user revisits a poll they've already voted on.
7. Add an authentication templates

## Acceptance Criteria
1. A navigation bar is present with options for users to “Login”, “Logout”, and "Register".
2. Both unauthenticated and authenticated users can view poll results.
4. A popup prompts unauthenticated users to log in or register when they attempt to vote.
5. Authenticated users can vote once per poll and can see their previously selected choice when revisiting a poll.
6. Authenticated users can change their vote during the active voting period.

## Tasks
All tasks were recorded on the [Iteration 3](https://github.com/users/Jwizzed/projects/1/views/12).