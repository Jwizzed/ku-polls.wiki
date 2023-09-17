## Poll Interaction

- Visitors have the ability to view and cast votes on polls that have been published.
- Polls are subject to a start and end date. Prior to the start date, they remain unpublished, and post the end date, they are considered closed.
- Once a poll is published, it becomes visible to all site visitors.
- Polls that are either unpublished or have already closed are not open for voting.
- In the event of an invalid poll URL, users are redirected to the homepage.
- If a user attempts to vote on a poll that isn't currently accepting votes, they are redirected to the homepage.
- The default order for displaying polls is based on their start date, with the most recent ones appearing first.

## User Authentication and Voting

- To cast a vote, users are required to log in.
- Users have the flexibility to modify their vote as long as the poll remains open.
- Unauthenticated users, or visitors, are restricted from voting. When such users access a poll's detail page, they are presented with a  link prompting them to log in.
- Every user is limited to one vote for each poll question. If a user revisits a poll they've already voted on, their previous choice is  highlighted among the list of options.

## Navigation and User Interface

- The navigation system offers links that connect the homepage, voting section, results page, and a link to return to the homepage.
- A navigation bar is prominently displayed, providing options for users to "Login", "Logout", and "Register".
- The homepage prominently lists all available polls for ease of access.
- Users, irrespective of their authentication status, can view the results of polls.
- The design of the poll results page has been enhanced to display vote totals in a column format, devoid of bullet points.

## Administrative Functions

- Administrators possess the capability to create, modify, and delete various poll elements including questions, choices, as well as start and end dates.

## Results and Data Display

- The results section showcases the total number of votes alongside the count of votes for each individual choice.
- Users can access and view the results of a poll without necessarily having to vote.

## Data Management

- All data pertaining to poll questions, choices, votes, and associated dates are securely stored within a database.
- Any data that is sensitive or specific to the environment is stored separately, ensuring it remains distinct from the main codebase.

## Testing and Development

- Unit tests have been automated on GitHub, set to execute with every modification to the code.