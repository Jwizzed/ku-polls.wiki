# What is Domain Model?
The domain model represents the key concepts and entities in the domain of the application and their relationships. It is an abstract representation of the real-world concepts, processes, and rules that shape the problem space.

# ku-polls domain model
<img width="695" alt="Screenshot 2566-09-14 at 21 16 45" src="https://github.com/Jwizzed/ku-polls/assets/101621268/8a99f96c-1671-4a2c-83d3-0c317762c2f3">

From the picture, It shows the overall domain model of this project,  There are 4 main entities which are:

- `Question`: This represents a poll question that users can vote on. It has attributes like question_text, pub_date, end_date etc. It has methods to check if the question is published, closed for voting etc.
- `Choice`: This represents a choice or option that users can vote for in a poll question. It is related to a Question and has attributes like choice_text. It tracks the votes received via the related Vote model.
- `Vote`: This represents a vote cast by a user for a particular Choice. It captures the user and choice related to the vote.
- `User`: This represents the user accounts who can participate in polls. It leverages the built-in Django User model.

# Relationships between entities:
- A `Question` can have multiple `Choices` associated with it in a one-to-many relationship.
- A `Choice` will have one parent `Question`.
- A `Vote` is related to one `Choice` and one `User`, capturing who voted for what.
- A `User` can have multiple `Votes` across different `Choices` and `Questions`.
