# Setup and basics

### 1. Setup
To start using any other commands you need to set up the bot with `/setup #channel @role [OPT: @role x4]`. <br />
First choose a channel where you want to Forseti to log strikes, mutes, bans, invite blocks, cleared messages, or kicked users during raid mode. <br />
Then select at least one role that is allowed to use the admin features of the bot, which include all except `/check`. <br />

![Screenshot_82](https://user-images.githubusercontent.com/51161912/218745415-dd48c7be-1de5-454e-a17b-c4a95588ae8d.png)

>You can select up to 4 roles in case you have several stages in your moderation ladder. <br />

### 2. Adding Mute Role
Before being able to use `/mute`, `/ban`, `/silentban`, and using the strike moderation features you have to set a dedicated muted role. <br />

Use `/mute @role` to choose a role from your server that muted people will be assigned automatically when they reach a certain amount of strikes, or when you manually mute them. The role should restrict users from writing or seeing regular channels for it to work as a punishment. <br />

![Screenshot_80](https://user-images.githubusercontent.com/51161912/218707991-b05b7539-14ea-47ed-9697-d8dd9828619f.png)

>Make sure to put the muted role above the regular user roles, otherwise, it will not override them. <br />
>
>![Screenshot_81](https://user-images.githubusercontent.com/51161912/218708213-66106870-82f9-40ee-913a-46eba9840852.png)
