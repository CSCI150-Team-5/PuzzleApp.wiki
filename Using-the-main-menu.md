# Important Note
While developing your games it is best to just make local variables to simulate your settings. The main menu is created in the splash screen and never destroyed. Therefore to use it you have to play the app from the SplashScreen. That is annoying when you have to edit in the game scene then switch to the splash menu screen, run the game, click on your game in the menu then finally see your game run. No, easier to just use hard coded variables for now and when you are ready you can then link those variables straight to the main menu.
The following are instructions for setting up and linking your code to the main menu but I will help everyone personally when the time comes.

# To know when the menu has been opened or closed
Add this line to the awake function of your class
`MainMenuController.onChange += MenuHandler;`
And then make the MenuHandler function anywhere in the class
`private void MenuHandler(bool b){ }`
That function will be called every time the menu button is pressed. b will be true when the menu was just opened and false when the menu is closed.

# To make your own custom settings menu
Add the following line to the top of the MainMenuController script
`	public GameObject yourgamePanel;`
In the SplashScreen Scene, copy the pnl_snake under the Menu object and rename it.
Select Menu in the Hierarchy then drag your copied panel to the new panel slot under Main Menu Controller (script).
At this point, you can add or remove whatever controls you need.
In the Main Menu Controller script you can add any variables you need to hold the values from the controls you made.
At the bottom of the script make getters and setters for the variables.
When you select any of the controls you will see an OnValueChanged section. 
1.	If you are just reusing a control that already exists skip to step 4
2.	Click the + sign in the bottom corner of the OnValueChanged
3.	Drag the Menu item from Hierarchy to below the words runtime only
4.	Pull down the menu next to runtime only
5.	Select MainMenuController -> your setter.
# To access any value in the menu
`	MainMenuController.instance.yourGetterFunction();`