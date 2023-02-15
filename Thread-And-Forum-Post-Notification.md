# Setting Up And Using The Thread And Forum Post Notification

This feature has been built out of personal spite to not use a ticket bot, but rather use Discord's own features like threads or forum posts to create a ticket system.

## 1. Setting Up Thread And Forum Post Notification

Before continuing you first have to set a role that Forseti is going to ping whenever it detects a new thread or forum post being created. <br />

Use `/setup.thread-notification [#channel] [@role]`.

* `[#channel]` Select the channel you want to be pinged in
* `[@role]` Specify which role should be pinged

## 2. Setting Up Thread And Forum Post Exceptions

Now that we have set up the thread and forum post notification we need to specify some exceptions. <br />
Since Forseti will look for _any_ new post, 

