In the second week I aimed to complete the PHP CRUD code for managing the records in the database and back and forth transfer with the game application. The PHP side has not presented any problems so setting up the data transfer next week should be straightforward.

The rest of the week has been spent developing a basic view of the High Scores screen utilizing the rendering of dynamic text. This relies on an image asset of numbers and code that runs over each value in an Int Array, evaluating each by Unicode and then using that value to print the numbers to the screen based on the numbers position in the image map:

![highscore screen rendering](https://raw.githubusercontent.com/jagfiend/pete_wond_601_sdkd/master/pw_wiki_assets/002_numbers.png)

This is working and is ok as a basic setup but at this point I am not sure if I will be able to develop it further to cover all alphanumeric values as would be necessary to render the information as designed of a more complex array of player names, scores, selfie image detail etc. This needs further investigation once the data transfer part of the application is working and something I can return to in the last few weeks of the project.

Finally I spent a lot of time fixing a bug with the pause button. The code seemed correct but the game would simply not pause despite the sound output and logcat indicating the button was being pressed, the game state was changing but not persisting. In addition returning to the preloaded game from the menu showed the functions to draw the pause screen were working:

![Pause problems](https://raw.githubusercontent.com/jagfiend/pete_wond_601_sdkd/master/pw_wiki_assets/002_paused.png)

After much frustration a simple Google search returned the solution. The change of state conditional code needed the addition of return statements to prevent multiple touch statements being sent to the update function (ie the code saw the pause button as being pressed twice, therefore setting the game state back to Running). This also required the conditional code to move below the remaining render code to ensure this still ran.

As a result of this extended trouble shooting the completion of the basic game functionality has rolled over into week 3.

[Week 3...](https://github.com/jagfiend/pete_wond_601_sdkd/wiki/Week-3-Basic-Game-Complete)