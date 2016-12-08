Title : Drawer Druwa
=============
![](http://postfiles12.naver.net/MjAxNjEyMDhfNjcg/MDAxNDgxMTM1NTM1NjM1.T6EAA-x4_vFPmkhN8-cQrcHIWwjsyssXwvaQrzFPXNEg.uZvucFvuMx8W42SUb7heJpE71bJfEmnZ2WQS_68W7Igg.PNG.junsoolee65/EEE.png?type=w3)
<br>

### Main Goal
 * To play exciting and educational game especially related to the major with others.<br>
   It is nice game for killing time also education! Our topics are relation to software terms.

### Brief description
 * Server provides a keyword related to the major(subject).
 * A drawer draws a picture related to the keyword.
 * The others get the drawing information in real time, and guess what the answer is.
 * The drawer changes in clockwise order.

Contents
----------
### Process for executing
 * Step 1 : __Login or create new account__
  * If user doesn't have account, press "join" to create an account. User can select character and input ID & PW.
  * Their ID , password and character are __stored in database.__
  * User enters ID and Password and presses "Login". Then, check if ID and password are identified within database.

 * Step 2 : __Enter into waiting room and making game room__
  * If checking is OK, Client socket is connected to server and enter to waiting room! 
  * In waiting room, user's IDs entered in waiting room are seen __in real time!__
  * Each user can create or enter game room. Each game room can accept __4 users maximum.__
  * A person who makes a game room is a host of the room.
  * Also each room's state is __stored in server__ if users create, enter, or leave game room.
   
 * Step 3 : __Starting game, "Get The Correct Answer"__
  * If a user presses "Start" button, game starts.
  * First host is examiner, examiner receives topic from server and can draw related to the topic. Others can see examiner's drawing __in real time__ and analogize the answer.
  * If users can't analogize answer at all, users can press "HINT" button to get hint once in a game.
  * When users except examiner get the correct answer or fixed time is out, other user becomes examiner. User who gets the 
    correct answer and the examiner get points. 
  * But if anyone can't solve, there's no points!

 * Step 4 : __End of game and exit game room__
  * Game should be continued for 5 matches. After 5th matches, a user who gets the most points becomes __winner__.
  * And Each user's points in the game room are stored, so if user's points exceed a fixed quantity, user's grade becomes higher.
  * User presses "exit" button to exit game room and returns to waiting room.

### Key features
  * __REAL-TIME SERVICE__
   * Users can see others id who access game and drawings of each examiners drawings.
   
  * __CHATTING SERVICE__
   * Users can chat in waiting room or in game room. It makes game more exciting and communicational!<br>
    ![](http://postfiles13.naver.net/MjAxNjEyMDhfMTY2/MDAxNDgxMTk4OTYwNjE4.qHJkDSPPxUDiw5ghEDiiOkDVgpFCGzDsAR0uDRMjPjYg.WK9gqkvOgrGTzW3Rnoolhs2Bgu-5FmzJ2gR_SYLersIg.PNG.junsoolee65/wiki2.PNG?type=w3)
    ![](http://postfiles3.naver.net/MjAxNjEyMDhfMTkz/MDAxNDgxMTk4OTYxMjA0.IEvsc1CzoLO0UgJ73MxUh4psu-2s3U_32QMlJDEs8f4g.ca8o3eREDj1EwCIWin05E_sVV236YL7YniydLYBy1zkg.PNG.junsoolee65/wiki3.PNG?type=w3)
    
     
  * __RELATION TO IT__
   * Our keywords are related to IT terms so it helps study ourselves.

  * __USING DATABASE__
   * User's data are stored in database. For example, ID, password, points, and also user's character(It is stored as integer).<br>
    ![](http://postfiles7.naver.net/MjAxNjEyMDhfNjEg/MDAxNDgxMTk4Njc0MjEx.Jj1Lg3woIdEozFyeH2QpesmhA-kywQln0PzwN7rE2kUg.bGYiitDg_YV5WwmZ0D3KDsr93pNgD8B5EVoUnWgwqgIg.PNG.junsoolee65/wiki1.PNG?type=w3)

Required technology & tools
----------
 1. Use Java Swing for GUI
 2. Making drawing board
 3. Multi-threading
  * Socket programming
 4. Divide level into hierarchical semester
 5. Use query for access to database

Member information & Roles
----------
### Information
 * 201533639 김하연 (ha_eon0824@naver.com)<br>
 * 201233307 박두상 (pesang72@gmail.com)<br>
 * 201533663 이준수 (junsoolee65@naver.com)

### Roles 
 * 김하연 : Make GUI format in game room and result class and overall design & Implement GameroomUI and hint for the game &     
           Proposal presentation
 * 박두상 : Find open source for drawing pad and implement the open source to our game & Making channelclass and Implement game executation & Final presentation
 * 이준수 : Making login frame for all users to log in to the game & Connect database to store data and load the stored data to the game channel & Manage Wiki page
 * Common : Analyzing and using open source code (drawing board) & overall implementaion

Timeline
----------
  * 10.11 ~ 10.28 : 
   * Meeting for designing ideas and find open source for drawing board.
  * 10.28 ~ 11.11 : 
   * Making GUI frame for login, channel, game room and make or find images to decorate.
   * First TA Meeting.
  * 11.11 ~ 11.25 : 
   * Implementation
    * Making user's information into database
    * Making TCP connection(using socket client to server)
    * Making Game rules
  * 11.25 ~ 12.08 : 
   * Second TA Meeting.
   * Tests for all modules and fix errors
   * Making final reports and visual aids for presentation
   * Preparing presentation