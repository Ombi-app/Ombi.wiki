###
**Setting up initially:**

Follow this guide:
https://support.discordapp.com/hc/en-us/articles/228383668-Intro-to-Webhooks

**Setting up mentions:**
1. Set the users Alias to the persons discord user ID. This can be found by right clicking their name and selecting "Copy ID". (Option is only visible while in Developer Mode - Can be enabled under Settings > Appearance.)

![](http://i65.tinypic.com/346q009.gif)

![](https://i.gyazo.com/242e87b58087f299f7c99abf916d7fd6.png)

2. Add <@{Alias}> to wherever you want to mention them in your notification template.

![](https://i.gyazo.com/b62d6afd02ec3271bbd1c395a3624b7d.png)

Extra tip: 
You can disable posting of everyone to make it a bot only channel, and the webhook can still post.

Note:
This will populate other areas of ombi with the 'Alias' instead of {RequestedUser} elsewhere in Ombi.
Such as the requests page.
![](https://i.imgur.com/cSEXxoZ.png)