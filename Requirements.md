1. Visitors can view and vote on published polls.
2. Users must log in to vote.
3. Users can change their vote while a poll is open.
4. Navigation provides links between the homepage, voting, results, and back to the homepage.
5. Polls have a start and end date. They are unpublished before start date and closed after end date.
6. Published polls are visible to all visitors.
7. Unpublished or closed polls cannot be voted on.
8. Administrators can create, edit, and delete poll questions, choices, start date, and end date.
9. Results show total votes and vote count per choice.
10. Homepage lists available polls.
11. Invalid poll URLs redirect to the homepage.
12. Poll questions, choices, votes, and dates are stored in a database.
13. Sensitive or environment-specific data is stored separately from code.
14. The application redirects the user to the homepage if they try to vote on a poll that is not currently open for voting.
15. Users can view poll results without voting
16. The poll results page is visually improved to show vote totals in a column without bullets.
17. Unit tests are automated on GitHub to run on every code change.
18. The default sort order for polls is by start date, newest first.
19. A navigation bar is present with options for users to “Login”, “Logout”, and "Register".
20. Both unauthenticated and authenticated users can view poll results.
21. Unauthenticated users (visitors) cannot vote. In this case, a poll's detail page has a link to login.
22. Each user is allowed only one vote per poll question.
23. If a user selects a poll he already voted for, the list of choices shows which choice he/she previously selected.