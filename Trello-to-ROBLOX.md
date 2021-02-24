# Trello to ROBLOX

Alright, so there are a couple or more ways to do this. You can:

* Use something like [Basic Admin Essentials 2.0](https://www.roblox.com/library/564796604/Basic-Admin-Essentials-2-0) _there are alternatives that you can use_
* Use [this module](https://drive.google.com/file/d/19HI6YPaeZdcBJ5j37bnJscOcuWiAC_u6/view?usp=sharing) that I created. (using nstrike's trello module)
* Make your own

For the sake of this, I'll be walking through using the module I created. Let's begin.

1. Download the module if you haven't already.
2. Import it into a place into Roblox Studio. When you open it and look at the children inside the folder, it should look like this: <br>
 ![](https://cdn.discordapp.com/attachments/802872079342633002/814030226102288394/aa.png)
3. Open the `Main` script and in the config table, add your list ID and ban message if you wish to change it. 
```lua
local config = {
	listID = "", --- The list ID.
	kickMessage = "You have been banned from this game.", --- The kick message when a banned player is banned.
}
```
4. Now open up the `TrelloAPI` module script and go to line 42 and add your Trello Key where it says `TRELLO_KEY_HERE`. <br>
```lua
(Line 42): --2. Copy & Paste your API Key from https://trello.com/app-key into ]] "TRELLO_KEY_HERE"; 
```	
5. Next, click on the `Token` StringValue and paste your trello token into the Value attribute. <br> 
![](https://cdn.discordapp.com/attachments/802872079342633002/814031615293521950/unknown.png).
6. Great. Now put the `trelloBans` folder into `ServerScriptServce` and remember to enable HTTPService.

And that should be it! 
