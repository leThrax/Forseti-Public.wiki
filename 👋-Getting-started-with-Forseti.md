# Welcome to the wiki for Forseti, your new modern moderation bot!

First some personal words from me: I am glad you've considered using Forseti as your potential new moderation bot!<br />
I've been working on this bot for over a year in my free time, besides working and finishing my informatics studies.<br />
The idea of Forseti started with not being fully satisfied with the old moderation bot I was working with within a community of over 14000 users.<br />
The whole bot started as a simple and lightweight ticket bot, which would detect new threads or forum posts and inform the staff about them.<br />
Since then it has grown with more features and a more modern solution by using slash commands, buttons, and select interactions.<br />

A huge inspiration for the features is [Vortex](https://github.com/jagrosh/Vortex) which I've been using for several years! If you want a more stable bot without slash commands please consider using this one and supporting Jagrosh!

### This wiki will guide you through the following:
* How to get started with the bot
* How to set up the bot
* How to use the moderation commands
* **‼️How to import Vortex mod logs‼️**
* How to use raid mode 
* How to use the thread and forum post notification 
* How to block invite links

## Requirements

* A discord server
* Basic discord experience with roles, different channel types, threads and forum posts
* Basic knowledge of using bots, especially slash commands
* The will to read through this wiki and documentation


## 1. Invite Forseti

To invite Forseti to your server, either click on this [link](https://discord.com/oauth2/authorize?client_id=941043705756917770&permissions=8&scope=applications.commands%20bot) to invite it to your server or search for it on the most-known bot pages!
You need to have **Discord administrator rights** to invite Forseti to your server. 

>Forseti will create its own role with granted admin rights to operate properly, make sure to put this role above most normal user roles, except for your moderation ones.

Make sure to give yourself a role with **Discord administrator rights** or you won't be able to use `/setup` later one!

## 2. Getting in-server help

Use `/help` to choose one out of 10 different topics you want to get more information about. <br />
It will give you a quick overview of the commands but also gives you the link to the corresponding wiki page for more detailed information.
Possible topics:
* Setup and basics
* Thread notification and channel exceptions
* Raid mode
* Clearing messages
* Using strike punishments and adding muted roles
* Using strikes, pardons and checking their current strikes
* Vortex import
* Banning and unbanning user
* Muting and unmuting user
* Blocking invite links

## 3. Setup

To start using any other commands you need to set up the bot with `/setup #channel @role [OPT: @role x4]`. <br />
First choose a channel where you want to Forseti to log strikes, mutes, bans, invite blocks, cleared messages, or kicked users during raid mode. <br />
Then select at least one role that is allowed to use the admin features of the bot, which include all except `/check`. <br />
>You can select up to 4 roles in case you have several stages in your moderation ladder. <br />