Welcome to the Quiz wiki!
This project was intended as a way to get more familiar with Websockets and JavaScript. It is modeled after QuizUp except that it allows for more simultaneous players and uses a web interface. The Android interface is planned for later. The majority of the game uses STOMP over Websockets so it should be adaptable to Android or other clients.  The login, account creation, topic selection and admin (addition of topics and questions) use Spring MVC.  There is also a REST interface for these functions.  That interface is described below.

The following is provided:
- account creation
- login (access to topic/question addition for user 'admin'
- topic selection (very small set of topics & questions. Needs many more to make it remotely interesting).
- handshake among players. Game created against a topic and number of players and players wait until all players have joined.  All players notified of their opponents and need to indicate their readiness to start.
- 5 second countdown before first question
- chat allowed at any point after players notified of their opponents. Can be a general message to all players or a private message to selected players.
- question is shown for a few seconds followed by the Answer options.
- 10 second digital clock counts down.
- elapsed time is sent in with the selected answer
- message displayed immediately whether it is right or wrong
- progress bar displays green starting from left for correct answers and yellow (no answer) and red (wrong) from right.
- game updates (other players guessing, game over message) are displayed in Game Updates section of screen, most recent messages at bottom.
- any reloading of page or leaving of the quiz page will cause websocket to be reset/previous game lost to that player.

Needed changes:
- more field vaidation
- Android interface
- topic deletion web/REST
- question editing & deletion web/REST
- preventing access to certain pages to logged-in users. 
- currently elapsed time to answer is only used as a tie breaker at the end of the game.  It would be better to indicate during the game which player has the time edge...possibly giving more weight to quick answer than to a slow right answer.
