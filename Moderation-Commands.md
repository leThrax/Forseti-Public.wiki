### Setting up strike punishment rules, using strikes, pardoning, muting, and banning users

# 1. Adding strike punishment rules

Do keep your server properly moderated with Forseti you can add individual strike rules for your server. <br />
Use `/add-strike-rule [strike-number] (OPT: [time] [result=mute] [result=ban] [result=permanent-ban])` to add a single strike rule to your server. <br />
* `[strike-number]` specifies the punishment at the given amount of strikes
* `[time]` specifies the time of a user being muted or banned in the format of `[t] min/h/d/w/mo/y` with minutes(min), hours(h), days(d), weeks(w), months(mo) and years(y). This can be left empty, the default is `0`
* `[result=mute]` specifies if the strike results in a mute. This can be left empty, the default is `false`
* `[result=ban]` specifies if the strike results in a temporary ban. This can be left empty, the default is `false`
* `[result=permanent-ban]` specifies if the strike results in a permanent ban. This can be left empty, the default is `false`

>**IMPORTANT RULES**
>* You cannot jump the number of strikes, each next strike punishment has to be one higher than the before.
>* You can add a strike without a time, once you have entered a rule with a time this option is disabled.
>* With increasing strikes, the time has to be higher than in the rule before.
>* If you enter a time you have to choose mute, ban, or permanent ban to be true.
>* You can only choose either mute, ban, or permanent ban to be true. 
>* If you select permanent ban to be true, you cannot set any time.

A collection of allowed strikes:

![Screenshot_83](https://user-images.githubusercontent.com/51161912/218746513-8050b2a8-2d56-4d30-8e21-c8478d165dfc.png)

![Screenshot_84](https://user-images.githubusercontent.com/51161912/218746566-49dfad36-dc36-4a30-8b98-9ecbe4f15f38.png)

![Screenshot_85](https://user-images.githubusercontent.com/51161912/218746583-944b9291-4a6b-4443-93f8-8d3c61fc3841.png)

![Screenshot_86](https://user-images.githubusercontent.com/51161912/218746654-347e20e0-3df7-4e24-8d26-b3a347436447.png)

>Strikes 3 & 4 are missing, but have the same look as in the 2nd screenshot

If you are not sure which settings you have already added, you can simply use get a list to get a handy list of your current settings. <br />

Sometimes it can happen that you have set the wrong time, or a strike should results in a mute instead of a ban even though you wanted the opposite. In this case, you sadly have to delete all strike settings for now. A feature deleting a specific rule might be added in the future! 

# 2. Get your servers' strike settings

If you want to check again which settings you currently have for your server, simply type `/display-strike-rules` and you will get a handy list with information about each setting with strike amount, mute or ban time, and permanent ban status.

Example: 

![Screenshot_87](https://user-images.githubusercontent.com/51161912/218747662-7b97f6d4-3c17-4292-9e13-2d2c63f9aae8.png)

