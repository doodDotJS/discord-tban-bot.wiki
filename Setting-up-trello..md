__**First of all, we need to set up Discord-to-Trello.**__
 
**Step one:**

You need to get your [app key](https://trello.com/app-key). Copy the random letters and numbers shown in front of you. It should look like this:

![](https://cdn.glitch.com/9f2f779a-110b-4152-bae1-3939cac6337d%2Fd7acf7dd-92ca-4d6c-bfb1-fbc1e5a5ad00.image.png?v=1586771656659)

_hidden so you dont hack me lol_

**Step Two:**

Next, you need to get your token. [Click me](https://trello.com/1/authorize?expiration=never&scope=read,write,account&response_type=token&name=Server%20Token&key=7f7923fd4c4817dbaff7b70800162e12) to get one. Scroll down and click "Allow" to generate a token.
**DO NOT SHARE THIS AS PEOPLE CAN HACK YOUR ACCOUNT WITH THIS** \
![](https://cdn.glitch.com/9f2f779a-110b-4152-bae1-3939cac6337d%2F02bed94b-df96-4f7b-87b8-c5e0a0e6d3ba.image.png?v=1586771847213)

Copy this and place it in `trelloToken` in the `config.json` file.

Then get the app key and place it in `trelloAppKey`.

![](https://cdn.glitch.com/9f2f779a-110b-4152-bae1-3939cac6337d%2F263c18f8-f767-464f-8a77-31d996dca68c.image.png?v=1585564812438)


**Step three:**

You need to get a list ID. To do this, create a trello board and create a list called `Ban List`. Create a card and click on it.

![](https://cdn.glitch.com/9f2f779a-110b-4152-bae1-3939cac6337d%2F7a47493a-dee3-4726-bd63-a293ed9dbd19.image.png?v=1586772150718)

At the end of the URL, or address bar, type `.json`.\
![](https://cdn.glitch.com/9f2f779a-110b-4152-bae1-3939cac6337d%2Ff72e7c3b-a7be-4a56-965e-2e76f5d213b0.image.png?v=1586772238710)

Find your listID by looking for a word called `list`. After this there will be a bunch of random numbers and letters. Copy this and paste it in `listID` in the `config.json` file.

![](https://cdn.glitch.com/9f2f779a-110b-4152-bae1-3939cac6337d%2Fe9b0ae68-ae86-4c09-b1ff-a6f60782c6ae.image.png?v=1586772395778)

**Great! So now we set up Discord-to-Trello. Now we need to sort out Trello-to-ROBLOX.**