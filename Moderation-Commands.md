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
>* If you enter a time you have to choose mute, ban, or permanent ban to be true.
>* You can only choose either mute, ban, or permanent ban to be true. 
>* If you select permanent ban to be true, you cannot set any time.

