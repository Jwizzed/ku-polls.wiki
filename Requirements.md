## Poll Interaction
- Visitors can view and vote on published polls.
- Polls have set start and end dates. Before the start they are hidden, and after the end they are closed.
- Once published, polls are visible to all visitors.
- Unpublished and expired polls cannot be voted on.
- Invalid poll URLs redirect users to the home page.
- If a poll isn't accepting votes, users are redirected to the home page.
- Polls are displayed in order of start date, with most recent first.

## User Authentication and Voting
- Users must log in to vote on polls.
- Users can change their vote while the poll is open.
- Unauthenticated visitors cannot vote. The poll page prompts them to log in.
- Each user is limited to one vote per poll question.
- If revisiting a voted poll, the user's previous choice is highlighted.

## Navigation and User Interface
- The navigation links connect the home, voting, results, and back to home.
- A top nav bar has Login, Logout, and Register.
- The homepage prominently lists all available polls.
- All users can view poll results.
- The results page displays vote totals in a clean column layout without bullets.

## Administrative Functions
- Admins can create, edit, and delete poll questions, choices, dates.
- Results and Data Display
- Results show total votes and count per choice.
- Users can view results without voting.

## Data Management
- All poll data is securely stored in a database.
- Sensitive or environment-specific data is stored separately from code.

## Testing and Development
- Unit tests run automatically on GitHub with code changes.