# Code file in src folder

## DeploymentController.vb
''' <summary>
''' The DeploymentController controls the players actions
''' during the deployment phase.
''' </summary>
Module DeploymentController 
	
    ''' <summary>
    ''' Handles user input for the Deployment phase of the game.
    ''' </summary>
    ''' <remarks>
    ''' Involves selecting the ships, deloying ships, changing the 
        direction
    ''' of the ships to add, randomising deployment, end then ending
    ''' deployment
    ''' </remarks>
    Public Sub HandleDeploymentInput() 

    ''' <summary>
    ''' The user has clicked somewhere on the screen, check if its 
        is a deployment and deploy
    ''' the current ship if that is the case.
    ''' </summary>
    ''' <remarks>
    ''' If the click is in the grid it deploys to the selected 
        location
    ''' with the indicated direction
    ''' </remarks>
    Private Sub DoDeployClick() 

    ''' <summary>
    ''' Draws the deployment screen showing the field and the ships
    ''' that the player can deploy.
    ''' </summary>
    Public Sub DrawDeployment() 

    ''' <summary>
    ''' Gets the ship that the mouse is currently over in the 
        selection panel.
    ''' </summary>
    ''' <returns>The ship selected or none</returns>
    Private Function GetShipMouseIsOver() As ShipName 



## DiscoveryController.vb

''' <summary>
''' The battle phase is handled by the DiscoveryController.
''' </summary>
Module DiscoveryController 
	
    ''' <summary>
    ''' Handles input during the discovery phase of the game.
    ''' </summary>
    ''' <remarks>
    ''' Escape opens the game menu. Clicking the mouse will
    ''' attack a location.
    ''' </remarks>
    Public Sub HandleDiscoveryInput() 

    ''' <summary>
    ''' Attack the location that the mouse if over.
    ''' </summary>
    Private Sub DoAttack() 

    ''' <summary>
    ''' Draws the game during the attack phase.
    ''' </summary>s
    Public Sub DrawDiscovery() 





















## EndingGameController.vb

''' <summary>
''' The EndingGameController is responsible for managing the interactions at the end
''' of a game.
''' </summary>

Module EndingGameController 

    ''' <summary>
    ''' Draw the end of the game screen, shows the win/lose state
    ''' </summary>
    Public Sub DrawEndOfGame() 

    ''' <summary>
    ''' Handle the input during the end of the game. Any interaction
    ''' will result in it reading in the highsSwinGame.
    ''' </summary>
    Public Sub HandleEndOfGameInput() 






























## GameController.vb (3 FUNCTION MISSING COMMENTS)
''' <summary>
''' The GameController is responsible for controlling the game,
''' managing user input, and displaying the current state of the
''' game.
''' </summary>
Public Module GameController 

    ''' <summary>
    ''' Returns the current state of the game, indicating which 
        screen is
    ''' currently being used
    ''' </summary>
    ''' <value>The current state</value>
    ''' <returns>The current state</returns>
    Public ReadOnly Property CurrentState() As GameState 

    ''' <summary>
    ''' Returns the human player.
    ''' </summary>
    ''' <value>the human player</value>
    ''' <returns>the human player</returns>
    Public ReadOnly Property HumanPlayer() As Player 

    ''' <summary>
    ''' Returns the computer player.
    ''' </summary>
    ''' <value>the computer player</value>
    ''' <returns>the conputer player</returns>
    Public ReadOnly Property ComputerPlayer() As Player 

    Sub New()  -MISSING COMMENTS

    ''' <summary>
    ''' Starts a new game.
    ''' </summary>
    ''' <remarks>
    ''' Creates an AI player based upon the _aiSetting.
    ''' </remarks>
    Public Sub StartGame() 

    ''' <summary>
    ''' Stops listening to the old game once a new game is started
    ''' </summary>

    Private Sub EndGame() 




    ''' <summary>
    ''' Listens to the game grids for any changes and redraws the 
        screen
    ''' when the grids change
    ''' </summary>
    ''' <param name="sender">the grid that changed</param>
    ''' <param name="args">not used</param>
    Private Sub GridChanged(ByVal sender As Object, ByVal args As 
    EventArgs) 

                                                                               Private Sub PlayHitSequence(ByVal row As Integer, ByVal column As Integer, ByVal showAnimation As Boolean) - MISSING COMMENTS

    ''' <summary>
    ''' Listens for attacks to be completed.
    ''' </summary>
    ''' <param name="sender">the game</param>
    ''' <param name="result">the result of the attack</param>
    ''' <remarks>
    ''' Displays a message, plays sound and redraws the screen
    ''' </remarks>
    Private Sub AttackCompleted(ByVal sender As Object, ByVal result    As AttackResult) 

         Private Sub PlayMissSequence(ByVal row As Integer, ByVal 
    column As Integer, ByVal showAnimation As Boolean) 
         - MISSING COMMENTS

    ''' <summary>
    ''' Completes the deployment phase of the game and
    ''' switches to the battle mode (Discovering state)
    ''' </summary>
    ''' <remarks>
    ''' This adds the players to the game before switching
    ''' state.
    ''' </remarks>
    Public Sub EndDeployment() 

    ''' <summary>
    ''' Gets the player to attack the indicated row and column.
    ''' </summary>
    ''' <param name="row">the row to attack</param>
    ''' <param name="col">the column to attack</param>
    ''' <remarks>
    ''' Checks the attack result once the attack is complete
    ''' </remarks>
    Public Sub Attack(ByVal row As Integer, ByVal col As Integer) 

    ''' <summary>
    ''' Gets the AI to attack.
    ''' </summary>
    ''' <remarks>
    ''' Checks the attack result once the attack is complete.
    ''' </remarks>
    Private Sub AIAttack() 
    ''' <summary>
    ''' Checks the results of the attack and switches to
    ''' Ending the Game if the result was game over.
    ''' </summary>
    ''' <param name="result">the result of the last
    ''' attack</param>
    ''' <remarks>Gets the AI to attack if the result switched
    ''' to the AI player.</remarks>
    Private Sub CheckAttackResult(ByVal result As AttackResult) 

    ''' <summary>
    ''' Handles the user SwinGame.
    ''' </summary>
    ''' <remarks>
    ''' Reads key and mouse input and converts these into
    ''' actions for the game to perform. The actions
    ''' performed depend upon the state of the game.
    ''' </remarks>
    Public Sub HandleUserInput() 

    ''' <summary>
    ''' Draws the current state of the game to the screen.
    ''' </summary>
    ''' <remarks>
    ''' What is drawn depends upon the state of the game.
    ''' </remarks>
    Public Sub DrawScreen() 

    ''' <summary>
    ''' Move the game to a new state. The current state is 
        maintained
    ''' so that it can be returned to.
    ''' </summary>
    ''' <param name="state">the new game state</param>
    Public Sub AddNewState(ByVal state As GameState) 

    ''' <summary>
    ''' End the current state and add in the new state.
    ''' </summary>
    ''' <param name="newState">the new state of the game</param>
    Public Sub SwitchState(ByVal newState As GameState) 

    ''' <summary>
    ''' Ends the current state, returning to the prior state
    ''' </summary>
    Public Sub EndCurrentState() 

    ''' <summary>
    ''' Sets the difficulty for the next level of the game.
    ''' </summary>
    ''' <param name="setting">the new difficulty level</param>
    Public Sub SetDifficulty(ByVal setting As AIOption) 





































## GameLogic.vb (MAIN FUNCTION MISSING COMMENT)

Module GameLogic 

    Public Sub Main() – MISSING COMMENT













































## GameResources.vb (Module MISSING COMMENT, 19 FUNCTION MISSING COMMENT)

Public Module GameResources – MISSING COMMENT

         Private Sub LoadFonts() – MISSING COMMENT
    Private Sub LoadImages() – MISSING COMMENT

    Private Sub LoadSounds() – MISSING COMMENT

    Private Sub LoadMusic() – MISSING COMMENT

    ''' <summary>
    ''' Gets a Font Loaded in the Resources
    ''' </summary>
    ''' <param name="font">Name of Font</param>
    ''' <returns>The Font Loaded with this Name</returns>

    Public Function GameFont(ByVal font As String) As Font 
    ''' <summary>
    ''' Gets an Image loaded in the Resources
    ''' </summary>
    ''' <param name="image">Name of image</param>
    ''' <returns>The image loaded with this name</returns>

    Public Function GameImage(ByVal image As String) As Bitmap 

    ''' <summary>
    ''' Gets an sound loaded in the Resources
    ''' </summary>
    ''' <param name="sound">Name of sound</param>
    ''' <returns>The sound with this name</returns>

    Public Function GameSound(ByVal sound As String) As SoundEffect 

    ''' <summary>
    ''' Gets the music loaded in the Resources
    ''' </summary>
    ''' <param name="music">Name of music</param>
    ''' <returns>The music with this name</returns>

    Public Function GameMusic(ByVal music As String) As Music 
    ''' <summary>
    ''' The Resources Class stores all of the Games Media Resources,        such as Images, Fonts
    ''' Sounds, Music.
    ''' </summary>

    Public Sub LoadResources() 

   Private Sub ShowLoadingScreen() – MISSING COMMENT

   Private Sub PlaySwinGameIntro() – MISSING COMMENT

   Private Sub ShowMessage(ByVal message As String, ByVal number 
   As    Integer) – MISSING COMMENT

   Private Sub EndLoadingScreen(ByVal width As Integer, ByVal height        As Integer) – MISSING COMMENT

   Private Sub NewFont(ByVal fontName As String, ByVal filename As 
   String, ByVal size As Integer) – MISSING COMMENT

   Private Sub NewImage(ByVal imageName As String, ByVal filename As     String) – MISSING COMMENT

   Private Sub NewTransparentColorImage(ByVal imageName As String, 
   ByVal fileName As String, ByVal transColor As Color) 
      – MISSING COMMENT

   Private Sub NewTransparentColourImage(ByVal imageName As String,
   ByVal fileName As String, ByVal transColor As Color) 
      – MISSING COMMENT

   Private Sub NewSound(ByVal soundName As String, ByVal filename 
   As String) – MISSING COMMENT

   Private Sub NewMusic(ByVal musicName As String, ByVal filename 
   As String) – MISSING COMMENT

   Private Sub FreeFonts() – MISSING COMMENT

   Private Sub FreeImages() – MISSING COMMENT

   Private Sub FreeSounds() – MISSING COMMENT

   Private Sub FreeMusic() – MISSING COMMENT

   Public Sub FreeResources() – MISSING COMMENT









## GameState.vb
''' <summary>
''' The GameStates represent the state of the Battleships game play.
''' This is used to control the actions and view displayed to
''' the player.
''' </summary>

Public Enum GameState 
    ''' <summary>
    ''' The player is viewing the main menu.
    ''' </summary>
    ViewingMainMenu 

    ''' <summary>
    ''' The player is viewing the game menu
    ''' </summary>
    ViewingGameMenu 

    ''' <summary>
    ''' The player is looking at the high scores
    ''' </summary>
    ViewingHighScores 

    ''' <summary>
    ''' The player is altering the game settings
    ''' </summary>
    AlteringSettings 

    ''' <summary>
    ''' Players are deploying their ships
    ''' </summary>
    Deploying 

    ''' <summary>
    ''' Players are attempting to locate each others ships
    ''' </summary>
    Discovering 

    ''' <summary>
    ''' One player has won, showing the victory screen
    ''' </summary>
    EndingGame 

    ''' <summary>
    ''' The player has quit. Show ending credits and terminate the 
        game
    ''' </summary>
    Quitting 

## HighScoreController.vb
''' <summary>
''' Controls displaying and collecting high score data.
''' </summary>
''' <remarks>
''' Data is saved to a file.
''' </remarks>
Module HighScoreController 

    ''' <summary>
    ''' The score structure is used to keep the name and
    ''' score of the top players together.
    ''' </summary>
    Private Structure Score : Implements IComparable 

       ''' <summary>
       ''' Allows scores to be compared to facilitate sorting
       ''' </summary>
       ''' <param name="obj">the object to compare to</param>
       '' <returns>a value that indicates the sort order</returns>
       Public Function CompareTo(ByVal obj As Object) 
       As Integer Implements System.IComparable.CompareTo 

    ''' <summary>
    ''' Loads the scores from the highscores text file.
    ''' </summary>
    ''' <remarks>
    ''' The format is
    ''' # of scores
    ''' NNNSSS
    ''' 
    ''' Where NNN is the name and SSS is the score
    ''' </remarks>
    Private Sub LoadScores() 

    ''' <summary>
    ''' Saves the scores back to the highscores text file.
    ''' </summary>
    ''' <remarks>
    ''' The format is
    ''' # of scores
    ''' NNNSSS
    ''' 
    ''' Where NNN is the name and SSS is the score
    ''' </remarks>
    Private Sub SaveScores() 


    ''' <summary>
    ''' Draws the high scores to the screen.
    ''' </summary>
    Public Sub DrawHighScores() 

    ''' <summary>
    ''' Handles the user input during the top score screen.
    ''' </summary>
    ''' <remarks></remarks>
    Public Sub HandleHighScoreInput() 

    ''' <summary>
    ''' Read the user's name for their highsSwinGame.
    ''' </summary>
    ''' <param name="value">the player's sSwinGame.</param>
    ''' <remarks>
    ''' This verifies if the score is a highsSwinGame.
    ''' </remarks>
    Public Sub ReadHighScore(ByVal value As Integer) 































## MenuController.vb
''' <summary>
''' The menu controller handles the drawing and user interactions
''' from the menus in the game. These include the main menu, game
''' menu and the settings m,enu.
''' </summary>

Module MenuController 

    ''' <summary>
    ''' The menu structure for the game.
    ''' </summary>
    ''' <remarks>
    ''' These are the text captions for the menu items.
    ''' </remarks>
    Private ReadOnly _menuStructure As String()() = { _
                New String() {"PLAY", "SETUP", "SCORES", "QUIT"}, _
                New String() {"RETURN", "SURRENDER", "QUIT"}, _
                New String() {"EASY", "MEDIUM", "HARD"}} 

    ''' <summary>
    ''' Handles the processing of user input when the main menu is 
        showing
    ''' </summary>
    Public Sub HandleMainMenuInput() 

    ''' <summary>
    ''' Handles the processing of user input when the main menu is 
        showing
    ''' </summary>
    Public Sub HandleSetupMenuInput() 

    ''' <summary>
    ''' Handle input in the game menu.
    ''' </summary>
    ''' <remarks>
    ''' Player can return to the game, surrender, or quit entirely
    ''' </remarks>
    Public Sub HandleGameMenuInput() 









    ''' <summary>
    ''' Handles input for the specified menu.
    ''' </summary>
    ''' <param name="menu">the identifier of the menu being 
        processed</param>
    ''' <param name="level">the vertical level of the menu</param>
    ''' <param name="xOffset">the xoffset of the menu</param>
    ''' <returns>false if a clicked missed the buttons. This can 
    be used to check prior menus.</returns>
    Private Function HandleMenuInput(ByVal menu As Integer, 
    ByVal level As Integer, ByVal xOffset As Integer) As Boolean 

    ''' <summary>
    ''' Draws the main menu to the screen.
    ''' </summary>
    Public Sub DrawMainMenu() 

    ''' <summary>
    ''' Draws the Game menu to the screen
    ''' </summary>
    Public Sub DrawGameMenu() 

    ''' <summary>
    ''' Draws the settings menu to the screen.
    ''' </summary>
    ''' <remarks>
    ''' Also shows the main menu
    ''' </remarks>
    Public Sub DrawSettings() 

    ''' <summary>
    ''' Draw the buttons associated with a top level menu.
    ''' </summary>
    ''' <param name="menu">the index of the menu to draw</param>
    Private Sub DrawButtons(ByVal menu As Integer) 













    ''' <summary>
    ''' Draws the menu at the indicated level.
    ''' </summary>
    ''' <param name="menu">the menu to draw</param>
    ''' <param name="level">the level (height) of the menu</param>
    ''' <param name="xOffset">the offset of the menu</param>
    ''' <remarks>
    ''' The menu text comes from the _menuStructure field. The level        indicates the height
    ''' of the menu, to enable sub menus. The xOffset repositions 
        the menu horizontally
    ''' to allow the submenus to be positioned correctly.
    ''' </remarks>
    Private Sub DrawButtons(ByVal menu As Integer, ByVal level 
    As Integer, ByVal xOffset As Integer) 

    ''' <summary>
    ''' Determined if the mouse is over one of the button in the 
        main menu.
    ''' </summary>
    ''' <param name="button">the index of the button to check
        </param>
    ''' <returns>true if the mouse is over that button</returns>
    Private Function IsMouseOverButton(ByVal button As Integer) 
    As Boolean 

    ''' <summary>
    ''' Checks if the mouse is over one of the buttons in a menu.
    ''' </summary>
    ''' <param name="button">the index of the button to check
        </param>
    ''' <param name="level">the level of the menu</param>
    ''' <param name="xOffset">the xOffset of the menu</param>
    ''' <returns>true if the mouse is over the button</returns>
    Private Function IsMouseOverMenu(ByVal button As Integer, 
    ByVal level As Integer, ByVal xOffset As Integer) As Boolean 

    ''' <summary>
    ''' A button has been clicked, perform the associated action.
    ''' </summary>
    ''' <param name="menu">the menu that has been clicked</param>
    ''' <param name="button">the index of the button that was 
        clicked</param>
    Private Sub PerformMenuAction(ByVal menu As Integer, 
    ByVal button As Integer) 




    ''' <summary>
    ''' The main menu was clicked, perform the button's action.
    ''' </summary>
    ''' <param name="button">the button pressed</param>
    Private Sub PerformMainMenuAction(ByVal button As Integer) 

    ''' <summary>
    ''' The setup menu was clicked, perform the button's action.
    ''' </summary>
    ''' <param name="button">the button pressed</param>
    Private Sub PerformSetupMenuAction(ByVal button As Integer) 

    ''' <summary>
    ''' The game menu was clicked, perform the button's action.
    ''' </summary>
    ''' <param name="button">the button pressed</param>
    Private Sub PerformGameMenuAction(ByVal button As Integer) 
































## UtilityFuctions.vb (6 FUNCTION MISSING COMMENT)
''' <summary>
''' This includes a number of utility methods for
''' drawing and interacting with the Mouse.
''' </summary>
Module UtilityFunctions 

    ''' <summary>
    ''' Determines if the mouse is in a given rectangle.
    ''' </summary>
    ''' <param name="x">the x location to check</param>
    ''' <param name="y">the y location to check</param>
    ''' <param name="w">the width to check</param>
    ''' <param name="h">the height to check</param>
    ''' <returns>true if the mouse is in the area checked</returns>
    Public Function IsMouseInRectangle(ByVal x As Integer, ByVal y 
    As Integer, ByVal w As Integer, ByVal h As Integer) As Boolean 

    ''' <summary>
    ''' Draws a large field using the grid and the indicated 
        player's ships.
    ''' </summary>
    ''' <param name="grid">the grid to draw</param>
    ''' <param name="thePlayer">the players ships to show</param>
    ''' <param name="showShips">indicates if the ships should be 
        shown</param>
    Public Sub DrawField(ByVal grid As ISeaGrid, ByVal thePlayer 
    As Player, ByVal showShips As Boolean) 

    ''' <summary>
    ''' Draws a small field, showing the attacks made and the 
        locations of the player's ships
    ''' </summary>
    ''' <param name="grid">the grid to show</param>
    ''' <param name="thePlayer">the player to show the ships of
        </param>
    Public Sub DrawSmallField(ByVal grid As ISeaGrid, 
    ByVal thePlayer As Player) 










    ''' <summary>
    ''' Draws the player's grid and ships.
    ''' </summary>
    ''' <param name="grid">the grid to show</param>
    ''' <param name="thePlayer">the player to show the ships of
        </param>
    ''' <param name="small">true if the small grid is shown</param>
    ''' <param name="showShips">true if ships are to be shown
        </param>
    ''' <param name="left">the left side of the grid</param>
    ''' <param name="top">the top of the grid</param>
    ''' <param name="width">the width of the grid</param>
    ''' <param name="height">the height of the grid</param>
    ''' <param name="cellWidth">the width of each cell</param>
    ''' <param name="cellHeight">the height of each cell</param>
    ''' <param name="cellGap">the gap between the cells</param>
    Private Sub DrawCustomField(ByVal grid As ISeaGrid, 
    ByVal thePlayer As Player, ByVal small As Boolean, 
    ByVal showShips As Boolean, ByVal left As Integer, 
    ByVal top As Integer, ByVal width As Integer, 
    ByVal height As Integer, ByVal cellWidth As Integer, 
    ByVal cellHeight As Integer, ByVal cellGap As Integer) 

    ''' <summary>
    ''' The message to display
    ''' </summary>
    ''' <value>The message to display</value>
    ''' <returns>The message to display</returns>
    Public Property Message() As String 

    ''' <summary>
    ''' Draws the message to the screen
    ''' </summary>
    Public Sub DrawMessage() 

    ''' <summary>
    ''' Draws the background for the current state of the game
    ''' </summary>
    Public Sub DrawBackground() 

   Public Sub AddExplosion(ByVal row As Integer, ByVal col As 
   Integer) – MISSING COMMENT

   Public Sub AddSplash(ByVal row As Integer, ByVal col As Integer) 
      – MISSING COMMENT

   Private Sub AddAnimation(ByVal row As Integer, ByVal col 
   As Integer, ByVal image As String) – MISSING COMMENT


   Public Sub UpdateAnimations() – MISSING COMMENT

   Public Sub DrawAnimations() – MISSING COMMENT

   Public Sub DrawAnimationSequence() – MISSING COMMENT












































