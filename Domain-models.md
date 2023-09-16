
The domain model represents the structure and relationships of key entities within our project. It outlines the main classes and their associations, attributes, and methods.


![](https://raw.githubusercontent.com/ChaiyawutTar/ku-polls/main/Diagram/Domain_model.jpeg)
## User

Attributes:
- id (Integer)
- username (String)
- email (String)
- Additional attributes can be added as needed.

Methods:
- `__str__()`: Returns a String representation of the User.

Associations:
- User can submit a vote on a Question.

## Question

Attributes:
- id (Integer)
- question_text (String)
- pub_date (DateTime)
- end_date (DateTime)

Methods:
- `__str__()`: Returns a String representation of the Question.
- `was_published_recently()`: Checks if the Question was published recently.
- `is_published()`: Checks if the Question is published.
- `can_vote()`: Checks if a User can vote on the Question.

Associations:
- Each Question can have multiple Choices.

## Choice

Attributes:
- id (Integer)
- choice_text (String)
- votes (Integer)

Methods:
- `__str__()`: Returns a String representation of the Choice.

Associations:
- Each Question can have multiple Choices.

## Vote

Attributes:
- id (Integer)
- user_id (Integer)
- choice_id (Integer)

Associations:
- User records their selection (Vote) on a Choice.
- Choice is chosen by a User.
