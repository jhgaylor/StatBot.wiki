[added] - best, worst, lane flag to counter, intel

[rooted out nasty bug that led to error swallowing]

[refactor - going to factor the request mechanism out as well as some more mixpanel love]

[omg the pain of getting the bot to send a presence update on response to friendship being confirmed (subscribe presence)] [show some examples of digging into source to figure things out] [how i reverse engineered the presence to send] https://github.com/markstory/hubot-xmpp/blob/db53da398fbe597cfa36de0117b8f6b80caf0f77/src/xmpp.coffee#L227 