
* select dataset from 17lands

* decklists are already tokenized since each card is a separate column
* trained on 39-card decks, predict last card
* challenge: the last card is selected under constraint of the cards available in the draft / sealed card pool.

other possible interesting questions
* which card combinations have the greatest impact on success?
  * which embedding features correlate most strongly with wins?
* unsupervised learning to identify deck types?
  * somehow use card embedding aggregation?