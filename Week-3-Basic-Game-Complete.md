In the third week I aimed to complete the game and stitch it together with code developed from an example at Android Hive. However, due to illness and a slow start on fixing a couple of bugs in the game development as well problems getting the example data transfer code working I have pushed back trying to stitch the code together until week 4. 

I have however managed to get a basic self-contained version of the game completed. It is now possible to play the game pretty much as described in the proposal and it will automatically save new high scores into the array used to populate the default high scores table:

![the game in action](https://raw.githubusercontent.com/jagfiend/pete_wond_601_sdkd/master/pw_wiki_assets/003_game_complete.png)

The functionality for the different tiles is working correctly as is the dynamically updating text for the score and time. It took some time to work out how to properly relate the tickTime to the delta time and in respect of this I have simplified the game mechanic for black tiles. They now just decrement the time by a set amount rather than increase the rate of decay.

The data transfer code problem turned out to be a simple issue with the URL. For local testing purposes the address needs to be set to the current machine IP and the testing device connected to the same WIFI address:

![fixed data transfer code](https://raw.githubusercontent.com/jagfiend/pete_wond_601_sdkd/master/pw_wiki_assets/003_url_code.png)

[Week 4...](https://github.com/jagfiend/pete_wond_601_sdkd/wiki/Week-4-Data-Transfer)