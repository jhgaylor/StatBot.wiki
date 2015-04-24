StatBot was a wild ride. I set out to build a chat bot for League of Legends and some web tooling around it to help support some more complicated features. I released a mostly working prototype after 4 days and it received hundreds of users, processed thousands of requests, and was seen by tens of thousands. In my opinion, `StatBot`'s launch was a success and there is evidence that LoL players would like for it to exist. However, a Riot employee pointed out what several Reditters had already mentioned... that Riot took a hard stance about 2 months ago that apps would not be given an API key if they are also connecting the XMPP chat service. I will reach out to Riot to let them know about my tool and request an API token but I don't expect that they will chance their stance or make an exception.

[what i enjoyed about the process - Launching a consumer product was thrilling. HiJacking the responseReading. fuzzy matching champ names.]
[biggest success - DataSources/Commands]

[what i'd do differently - not skimping on mixpanel. roll my own landing page. fuzzy name matching.]
[biggest mistake - letting the riot thing slip through the cracks due to lapse in time since research was done and starting on the project.]

[future of this project regardless - abstract DataSource/Command into a package] [generate express bindings from command definitions - this would be useful for anyone using the DS/C package to proxy other io]
