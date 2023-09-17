## Poll Interaction
1. Visitors can view and vote on published polls.
2. Polls have set start and end dates. Before the start they are hidden, and after the end they are closed.
3. Once published, polls are visible to all visitors.
4. Unpublished and expired polls cannot be voted on.
5. Invalid poll URLs redirect users to the home page.
6. If a poll isn't accepting votes, users are redirected to the home page.
7. Polls are displayed in order of start date, with most recent first.

## User Authentication and Voting
1. Users must log in to vote on polls.
2. Users can change their vote while the poll is open.
3. Unauthenticated visitors cannot vote. The poll page prompts them to log in.
4. Each user is limited to one vote per poll question.
5. If revisiting a voted poll, the user's previous choice is highlighted.

## Navigation and User Interface
1. The navigation links connect the home, voting, results, and back to home.
2. A top nav bar has Login, Logout, and Register.
3. The homepage prominently lists all available polls.
4. All users can view poll results.
5. The results page displays vote totals in a clean column layout without bullets.

## Administrative Functions
1. Admins can create, edit, and delete poll questions, choices, dates.
2. Results and Data Display
3. Results show total votes and count per choice.
4. Users can view results without voting.

## Data Management
1. All poll data is securely stored in a database.
2. Sensitive or environment-specific data is stored separately from code.

## Testing and Development
1. Unit tests run automatically on GitHub with code changes.