Today is the last day of development on the bot. The goal is to add a few commands, progress on the Mixpanel integration, get errors reporting properly, and hopefully have the bot able to request friendship with players. Tomorrow is launch day one way or another :8ball: 

Using the already available datasource `riot.ranked_stats` I was able to quickly add the best and worst commands. They essentially just sort and format the existing data set.

Adding the lane flag to the counter command was also really nice. Players some time want to play champions in lanes other than their most popular lane. For instance, Swain is traditionally a mid laner but can be played top. Now, determine how to counter that swain player with `counter swain --lane top`. Thanks to [@amos90](https://github.com/amos90) for that request.

One of the more important commands in my opinion is `intel`. (Note from the future - it wasn't that important. Only ranked players really cared.) It allows a player to look up information about the players in the game they are currently in. Using it they can determine if their laning opponent is familiar with his or her champion as well as look for particularly strong players on either side. It used [op.gg](http://na.op.gg/) as a data source but given more time I could have gotten the data directly from Riot's api.

There was a particularly nasty bug in the system leading to errors just disappearing. The application would fail... silently! The error was in a section of the code that [resolved a promise using a callback](https://github.com/jhgaylor/StatBot/blob/master/statbot_api/src/DataSource.js#L41-L52). It simply wasn't rejecting the promise if the callback itself threw an error. Passing that error through resolved the issue.

In an effort to collect as much data as possible during the launch, I'm enhancing the Mixpanel event logs. (Note from the future: I really wish I had been more thorough and uniform here.)

[omg the pain of getting the bot to send a presence update on response to friendship being confirmed (subscribe presence)] [show some examples of digging into source to figure things out] [how i reverse engineered the presence to send] https://github.com/markstory/hubot-xmpp/blob/db53da398fbe597cfa36de0117b8f6b80caf0f77/src/xmpp.coffee#L227 