Welcome to the Quiz wiki!
This project was intended as a way to get more familiar with Websockets and JavaScript. It is modeled after QuizUp except that it allows for more simultaneous players and uses a web interface. The Android interface is planned for later. The majority of the game uses STOMP over Websockets so it should be adaptable to Android or other clients.  The login, account creation, topic selection and admin (addition/deletion/edit of topics and questions) use either Spring MVC or REST.  
Note: online utilities were used for timer services--jquery.timer.js and progress bar display--progressbar.js.

The mysql database was used and the context.xml file contains the username "root" and password "" (empty).  Those should be updated if different in your mySQL.

The SQL database creation and population with some questions is in the db.sql file. In mySQL, the file can be read in via "source < path >\db.sql"

The WebSocket and REST interfaces are described below.

The following is provided:
- account creation
- login (access to topic/question addition for user 'admin')
- topic selection (very small set of topics & questions. Needs many more to make it remotely interesting).
- handshake among players. The game is created against a topic and number of players and the requesting players wait until all other players have joined.  All players are notified of their opponents usernames and of the need to indicate their own readiness to start.
- 5 second countdown before first question
- chat is allowed at any point after players are notified of their opponents. The messages can be general (to all players) or private (to selected players). 
- question is shown for a few seconds followed by the Answer options.
- 10 second digital clock counts down.
- elapsed time is sent in with the selected answer. Score not only depends on the right answer but on the elapsed time to answer. Each client's timer is local to the client.
- message displayed immediately whether it is right or wrong
- progress bar displays green starting from left for points for correct answers (points depends on time to correctly answer) and yellow (no answer) and red (wrong) from right.
- game updates (other players guessing, game over message) are displayed in Game Updates section of screen, most recent messages at bottom.
- any reloading of page or leaving of the quiz page will cause websocket to be reset/previous game lost to that player.

REST Interface is below followed by the STOMP over WebSocket interface:
-------------------------------------------------------------------------------
All REST requests are of content type JSON and all accept JSON

**Add User**
/Quiz/users is a POST and it has the following JSON structure:
{
   "user" : {
               "userId": "test",
                "password" : "test2",
                "hint" : "myhint",
                "emailAddress" : "test@test.com"
        },
                "confirmPassword" : "test2"

  }

The response is either:
1)

Status Code: 201 Created
Msg Body:

User test was successfully created!

or 2)

Status Code: 409 Conflict
Msg Body:

Username test already exists.

-------------------------------------------------------------------------------
**Login**
/Quiz/users/login is a POST and looks like...
{   "userId": "test",
    "password" : "test2"
  }

The response is either:
1)

Status Code: 200 OK
Msg body:

{"JSESSIONID":"18A753F0A419A41D17623F3ED014E69B","maxPlayers":"5","topic1":"Sports","topic2":"Monster Movies","topic3":"Arthur","topic4":"Horror Movies","topic5":"Magic School Bus","topic6":"Grays Anatomy","topic7":"Scrubs","topic12":"my new topic 24"}

or 2)

Status Code: 401 Unauthorized
Msg body:

{"message":"User/Password combination is not valid."}



-------------------------------------------------------------------------------
**choose topic and number of players (after successful login)**
Note: After response to this message, to continue the game with non-web client, the STOMP/WebSocket interface at the bottom of this page should be used.
/Quiz/game is a POST and looks like...

{
    "userId": "test",
    "topicId" : "3",
    "password" : "test2",
    "jsessionId" : "18A753F0A419A41D17623F3ED014E69B",
    "numberPlayers" : "1"
}

The response is either:
1)

Status Code: 200 OK
Msg body:

{"gameId":"9","allPlayersFound":"true"}

or 2)

Status Code: 200 OK

Msg body:
{"gameId":"11","message":"Game Found--Waiting for other players to join."}

or 3)

Status Code: 401 Unauthorized
Msg body:

{"message":"User/Password combination is not valid."}

or 4)
Status Code: 400 Bad Request
Msg body:

{"message":"Invalid topicId."}

or 5)
Status Code: 400 Bad Request
Msg body:
{"message":"Invalid numberPlayers."}



-------------------------------------------------------------------------------
**Get Hint for user**
/Quiz/users/hint is a POST and looks like...
{    "userId": "test"
  }

The response is either:
1)

Status Code: 200 OK
Msg body:

myhint

or 2)

Status Code: 400 Bad Request
Msg body:

User 'badtest' not found


-------------------------------------------------------------------------------
**Add Question**
/Quiz/questions is a POST and it has the following JSON structure:

{     "topicId"  : "7",
      "question": "This is my question ?",
       "option1"  : "yes it is",
      "option2"  : "no it is not",
      "option3"  : "none of these",
      "option4"  : "all of these",
      "answerIdx"  : "0"
  }

The response is either:
1)

Status Code: 201 Created
Msg Body:

/questions/12

or 2)

Status Code: 409 Conflict
Msg Body:

Question 'This is my question ?' already exists.

or 3)

Status Code: 400 Bad Request
Msg body:
Option 1 must be included.

(similarly for text fields)

-------------------------------------------------------------------------------
**Delete Question**
/Quiz/questions/# is a DELETE (# is the questionid of the question to be deleted)

The response is always:
1)

Status Code: 204 NO CONTENT

-------------------------------------------------------------------------------
**Add Topic**
/Quiz/topics is a POST and it has the following JSON structure:
{               "name": "test topic"
  }

The response is either:
1)

Status Code: 201 Created
Msg Body:

/topics/7

or 2)

Status Code: 409 Conflict
Msg Body:

Topic 'test topic' already exists.

or 3)

Status Code: 400 Bad Request
Msg Body:

Topic Name must be included.


-------------------------------------------------------------------------------
**Delete Topic**
/Quiz/topics/# is a DELETE (# is the topicid of the topic to be deleted)

The response is always:
1)

Status Code: 204 NO CONTENT

**Show Topics**
/Quiz/topics is a GET
example output:
[
  {
    "topicId": 1,
    "name": "Sports"
  },
  {
    "topicId": 2,
    "name": "Monster Movies"
  },
...
]

-------------------------------------------------------------------------------
**Show Questions**
/Quiz/questions is a GET

example output:
[
  {
    "questionId": 1,
    "topicId": 1,
    "question": "What sport was played by Arthur Ashe ?",
    "option1": "Football",
    "option2": "Baseball",
    "option3": "Tennis",
    "option4": "Auto Racing",
    "answerIdx": 2
  },
...
]

--------------------------------------------------
**STOMP over WebSocket interface:**  
After successful receipt of response to /Quiz/game the non-web client should do the following:  
Open a websocket to this URL: /Quiz/joinGame  
subscribe to the following URLs:  
/queue/{gameId}/{userId}/gameUpdates (for messages destined only for this user)  
/topic/{gameId}/gameUpdates (for messages destined for all players of the game),   
where {gameId} comes from the response to the /Quiz/game message and {userId} is the string userId of the player.
--------------------------------------------------
The following is the STOMP messaging that follows in game play (shown in approx order):  
**gameReady**
Incoming message to client:  
{"messageName":"gameReady","result":"Game with user 'b' can now begin!"}  
This message is received by the client where the earlier response to /Quiz/game contained the message: {"gameId":"11","message":"Game Found--Waiting for other players to join."}
--------------------------------------------------
**ready**
Outgoing message:
destination:/gameApp/joinGame/ready
{"gameId":66,"userId":"a","jsessionId":"18A753F0A419A41D17623F3ED014E69B"}  
The "ready" message is sent from the client after receipt of the "gameReady" message. The jsessionId was received in the earlier response to the /Quiz/game
--------------------------------------------------
**delayBeforeStart**
Incoming message:
{"playerList":{"numberOfPlayers":2,"player1":"a","player2":"b","player3":null,"player4":null,"player5":null},"messageName":"delayBeforeStart","totalNumberOfQuestions":10,"delayTime":"5"}  
The "delayBeforeStart message" is received by the client after the "ready" message has been sent.  It tells the client the full player list, total number of questions and the time to delay before giving the first question (countdown can be given for this length of time). 
--------------------------------------------------
**question**
Incoming message:
{"messageName":"question","questionNumber":1,"question":{"questionId":8,"topicId":3,"question":"Who is the current piano teacher of Arthur ?","option1":"Dr. Fugue","option2":"Mrs. Cardigan ","option3":"Mr. Caninus","option4":"Senora Perez","answerIdx":99}}  
The "question" message is received by the client approximately "delayTime" after the "delayBeforeStart" message.  The question should be displayed for 2 seconds before showing the options & starting the answer timer for 10 seconds. The "questionNumber" of "totalNumberOfQuestions" text can be displayed.
--------------------------------------------------
**answer**
Outgoing Message:
destination:/gameApp/joinGame/answer
{"gameId":67,"userId":"a","questionId":"6","guess":1,"answerTime":4400,"jsessionId":"18A753F0A419A41D17623F3ED014E69B"}  
The "answer" message is sent from the client after the answer options are displayed but before the 10 seconds have expired to answer the question.  The "guess" is the index of the answer option.  "option1" is 0, "option2" is 1, "option3" is 2 and "option4" is 3.  The "answerTime" is the elapsed time in milliseconds before the guess was made.
--------------------------------------------------
**answerRight**
Incoming message:
{"messageName":"answerRight","result":"Correct!"}  
The "answerRight" message is received by the client sometime after the "answer" message was sent if the answer was right.  The "result" can be displayed.
--------------------------------------------------
**answerWrong**
Incoming message:
{"messageName":"answerWrong","result":"Wrong!"}  
The "answerWrong" message is received by the client sometime after the "answer" message was sent if the answer was wrong. The "result" can be displayed.
--------------------------------------------------
**playerGuessed**
Incoming message:
{"messageName":"playerGuessed","result":"User 'a' just guessed!"}  
The "playerGuessed" message is received by the client sometime after the answer options are displayed when an opponent guesses an answer (either right or wrong).  The "result" can be displayed.
--------------------------------------------------
**questionResults**
Incoming Message:
{"messageName":"questionResults","game":{"gameId":66,"topicId":3,"totalPlayers":2,"numPlayers":2,"players":[{"player":"a","playerNumber":1,"validPlayer":true,"playerReady":true,"playerNumCorrect":0,"playerNumWrong":0,"playerNumNoAnswer":1,"playerPoints":0.0,"playerCurrQDone":true},{"player":"b","playerNumber":2,"validPlayer":true,"playerReady":true,"playerNumCorrect":0,"playerNumWrong":0,"playerNumNoAnswer":1,"playerPoints":0.0,"playerCurrQDone":true},{"player":null,"playerNumber":3,"validPlayer":false,"playerReady":false,"playerNumCorrect":0,"playerNumWrong":0,"playerNumNoAnswer":0,"playerPoints":0.0,"playerCurrQDone":false},{"player":null,"playerNumber":4,"validPlayer":false,"playerReady":false,"playerNumCorrect":0,"playerNumWrong":0,"playerNumNoAnswer":0,"playerPoints":0.0,"playerCurrQDone":false},{"player":null,"playerNumber":5,"validPlayer":false,"playerReady":false,"playerNumCorrect":0,"playerNumWrong":0,"playerNumNoAnswer":0,"playerPoints":0.0,"playerCurrQDone":false}],"currQIndex":1,"q1Id":8,"q2Id":0,"q3Id":0,"q4Id":0,"q5Id":0,"q6Id":0,"q7Id":0,"q8Id":0,"q9Id":0,"q10Id":0,"allPlayerUserIds":["a","b"]}}  
The "questionResults" message arrives approximately 12 seconds after the "question" message if any of the players doesn't answer. Otherwise, it would arrive sometime after the last player guesses.  The "playerPoints" should be displayed for all valid players.  The "playerNumberWrong" and "playerNumNoAnswer" may also be displayed in some way.
--------------------------------------------------
**gameResults**
{"messageName":"gameResults","game":{"gameId":66,"topicId":3,"totalPlayers":2,"numPlayers":2,"players":[{"player":"a","playerNumber":1,"validPlayer":true,"playerReady":true,"playerNumCorrect":0,"playerNumWrong":0,"playerNumNoAnswer":10,"playerPoints":0.0,"playerCurrQDone":true},{"player":"b","playerNumber":2,"validPlayer":true,"playerReady":true,"playerNumCorrect":0,"playerNumWrong":0,"playerNumNoAnswer":10,"playerPoints":0.0,"playerCurrQDone":true},{"player":null,"playerNumber":3,"validPlayer":false,"playerReady":false,"playerNumCorrect":0,"playerNumWrong":0,"playerNumNoAnswer":0,"playerPoints":0.0,"playerCurrQDone":false},{"player":null,"playerNumber":4,"validPlayer":false,"playerReady":false,"playerNumCorrect":0,"playerNumWrong":0,"playerNumNoAnswer":0,"playerPoints":0.0,"playerCurrQDone":false},{"player":null,"playerNumber":5,"validPlayer":false,"playerReady":false,"playerNumCorrect":0,"playerNumWrong":0,"playerNumNoAnswer":0,"playerPoints":0.0,"playerCurrQDone":false}],"currQIndex":10,"q1Id":8,"q2Id":5,"q3Id":6,"q4Id":10,"q5Id":11,"q6Id":9,"q7Id":3,"q8Id":12,"q9Id":4,"q10Id":7,"allPlayerUserIds":["a","b"]},"winners":["b","a"]}  
The "gameResults" message arrives approximately 12 seconds after the last "question" message if any of the players doesn't answer the last question. Otherwise, it would arrive sometime after the last player guesses the last question.  The "playerPoints" should be displayed for all valid players.  The "playerNumberWrong" and "playerNumNoAnswer" may also be displayed in some way. This message has the same contents as the "questionResults" message with the addition of the "winners" parameter.  The winners should be displayed.
--------------------------------------------------
**chat (outgoing - public)**
destination:/gameApp/joinGame/chat
Outgoing Message;
{"msgType":"public","gameId":67,"userId":"b","jsessionId":"18A753F0A419A41D17623F3ED014E69B","chatMessage":"hello"}  
The outgoing "chat" message ("public") is sent from the client when a message is to be sent to all opponents.  It can be sent anytime after the "delayBeforeStart" message is received.  The "userId" is the userId of the sender.  "msgType" indicates the message is to be sent to all ("public") of the opponents. 
--------------------------------------------------
**chat (outgoing - private)**
destination:/gameApp/joinGame/chat
Outgoing Message;
{"msgType":"private","gameId":67,"userId":"b","jsessionId":"18A753F0A419A41D17623F3ED014E69B","chatMessage":"hi","recipients":["a"]}  
The outgoing "chat" message ("private") is sent from the client when a message is to only selected opponents.  It can be sent anytime after the "delayBeforeStart" message is received.  The "userId" is the userId of the sender.  "msgType" indicates the message is to be sent to some ("private") of the opponents. The "recipients" field contains a list of the recipients.  (The recipients can be all of the players in the game).  The chat message display should indicate that it is a private message from the sender.
--------------------------------------------------
**chat (incoming)**
Incoming Message:
{"messageName":"chat","senderId":"admin","chatMessage":"hi yourself!","chatMsgType":"public"}  
The incoming "chat" message is received by the client when chat message should be displayed.  It can be received anytime after the "delayBeforeStart" message is received.  The "senderId" is the userId of the sender. It can have a "chatMsgType" of either "public" or "private" depending on whether it was sent as a private or public message.  The display should indicate if it is a private message.