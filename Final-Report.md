### 1. Title
 * Our title is "**Drawer Druwa**"<br><br>
![](http://blogfiles.naver.net/MjAxNjEyMDdfNzAg/MDAxNDgxMTEzOTM2MTg4.ptjKOLrPsNymx3-z5oLucnmUQp1Qg8pMDnXWL_C5TQog.P7FtBVeAAeqhJ0kjHmhOWuvnmTJvs2i5x15WJ6i4Hq0g.PNG.junsoolee65/Drawer_Druwa_%ED%8E%B8%EC%A7%91%EB%90%A8-1.png)
<br>

### 2. Member Information
 * 201533639 김하연 (ha_eon0824@naver.com)<br>
 * 201233307 박두상 (pesang72@gmail.com)<br>
 * 201533663 이준수 (junsoolee65@naver.com)

### 3. Main Goal
 * To play exiting and educational game especially related to the major with others.<br>
   It is nice game for killing time also an educational! Our topics are relation to software terms.

### 4. Brief description
 * Server provides a keyword related to the major(subject).
 * A drawer draws a picture related to the keyword.
 * The others get the drawing information real time, and guess what the answer is.
 * The drawer changes in clockwise order.

### 5. Contents
 * Step 1 : __Login or create new account__
  * If user doesn't have account, press "join" to create account. User can select character and input ID & PW.
  * Their ID , password, character are __stored in database.__
  * User enters ID and Password and presses "Login". Then, check ID and password are identified with database.
 * Step 2 : __Enter into waiting room and making game room__
  * If checking is OK, Client socket is connected to server and enter to waiting room! 
  * In waiting room, user's IDs which are entering in waiting room are seen __in real time!__
  * Each user can create or enter game room. Each game room can accept __4 users maximum.__
  * A person who makes a game room is a host of room.
  * Also each room's state is __stored in server__ if users create, enter, or leave game room.
   
 * Step 3 : __Starting game, "Get The Correct Answer"__
  * If press the "Start" button, game starts.
  * first host is examiner, examiner receive topic from server and can draw about topic. Others can see examiner's drawing __in real time__ and analogize the answer.
  * When users except examiner get the correct answer or fixed time is out, other user becomes examiner. User who gets the 
    correct answer and examiner get the points. 
  * But if anyone can't solve, there's no points!
 * Step 4
  *
In the channel
     - Users enter their information and then enter into the channel.
     - In channel, users can communicate via chatting service, and also can enter into game room.

    In the game room (game rule)
     - Each game room can accept maximum 4 users.
     - In the game room, one user draws picture related to the keyword that server provided.
     - Others can see drawing in real time and try to guess what correct answer is.
     - If the answer is correct, drawing turn is changed by clockwise order.
     - # users x 3 games are provided.
     - A user who has the most correct answers becomes a winner!

    Hierarchical level
     - In the game, we have 8 levels which is related to the year and semester. Hierarchical 1-1, 1-2, 2-1, .... , 4-2 levels.
     - As the game is educational, it could be good for the users if the level is divided into semester.

### Key features
    User can draw pictures and others can see in real time! (using open source)
    Also people can chat in channel or game room
    Level is divided into hierarchical semester, so the users can check how they are well known about their major.

### Required technology
    1. Use Java Swing for GUI
    2. Making drawing board
    3. Multi-threading
       -Socket programming
    4. Divide level into hierarchical semester

### Roles of members
    김하연 : GUI format in game room & presentation
    박두상 : GUI format in channel & final report
    이준수 : Server/client model & proposal
    Common : Analyzing and using open source code (drawing board)

### Timeline
    10.11 ~ 10.28 : Meeting for designing ideas & find open source
    10.28 ~ 11.11 : Making GUI frame(In channel and in game room)
    11.11 ~ 11.25 : Implementation(peer to peer service and client/server)
    11.25 ~ 12.08 : Tests for all modules and make report & prepare 