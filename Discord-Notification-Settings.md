###
**Discord Notifications:**

You must have a webhook set up for your chosen discord server or channel. [Follow this guide](https://support.discordapp.com/hc/en-us/articles/228383668-Intro-to-Webhooks)

**Setting up mentions:**
1. Set the user's 'Notification Preferences' to the person's discord user ID. This can be found by right clicking their name and selecting "Copy ID". (Option is only visible while in Developer Mode - this can be enabled under "Settings > Appearance".)

![](http://i65.tinypic.com/346q009.gif)

![](https://i.imgur.com/0F9QcB4.png)

2. Add `<@!{UserPreference}>` to whomever you want to mention in your notification template.

![](http://i66.tinypic.com/amv40l.png)

Refer to the [Notification Template Variables](https://github.com/tidusjar/Ombi/wiki/Notification-Template-Variables) for information on formatting your notifications.

Extra tip: 
You can disable posting of everyone to make it a bot only channel, and the webhook can still post.