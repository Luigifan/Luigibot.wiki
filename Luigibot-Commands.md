# User Commands List

- ?seen

  - Usage: `?seen <username>`

  - Example: `?seen Luigifan2010`

  - `Luigifan2010 was last seen at 7/9/2015 3:34:23 PM (EST)`

- ?slap
  - Usage: `?slap <username>`

  - Example: `?slap Luigifan2010`

  - `*Luigibot slaps Luigifan2010 around with a giant fish."`

- ?8ball, ?eightball, ?fortune
  - Usage: `?8ball <fortune>`

  - Example: `?8ball Will I ever get laid?`

  - `Reply hazy, try again.`

- ?commands, ?help
  - Usage: `?commands`

  - Writes a link to this page.

- ?lastfm
  - Usage: `?lastfm <lastfm username>`

  - Example: `?lastfm mrmiketheripper`

  - `mrmiketheripper last listened to Numb Sickened Eyes by Killswitch Engage`

- ?42
  - Usage: `?42`
  - Try it to find out!

- ?status
  - Usage: `?status`
  - Prints the status of various Luigibot commands.
  - `Slap Enabled: False. Eight Ball Enabled: True`

# Operator Commands List

- ?selfdestruct
  - Usage: `?selfdestruct`
  - Causes the bot to do a safe exit (saving databases/settings, etc)

- ?enable8ball, ?enableeightball
  - Usage: `?enable8ball`
  - Enables the eight ball command.

- ?disable8ball, ?disableeightball
  - Usage: `?disable8ball`
  - Disables the eight ball command.

- !enableslap
  - Usage: `!enableslap`
  - Enables the slap command.

- ?disableslap
  - Usage: `?disableslap`
  - Disables the slap command. 

- ?disablewelcome
  - Disables the welcome command on entry.

- ?enablewelcome
  - Enables the welcome command on entry.

# Command Line Commands List

In addition to these, when running Luigibot from the command line, you have access to a set of commands that you can enter into the command line. These are prefixed with a / as opposed to an !.

- /help
  - Shows a list of commands

- /me
  - Usage: `/me <text>`
  - Sends an action to the currently connected channel

- /enableslap
  - Enables the slap command.

- /disableslap
  - Disables the slap command.

- /enable8ball OR /enableeightball
  - Enables the eight ball command. 

- /disable8ball OR /disableeightball
  - Disables the eight ball command. 

- /disablewelcome
  - Disables the welcome command on entry.

- /enablewelcome
  - Enables the welcome command on entry.

- /msg
  - Usage: `/msg <user> <msg>`
  - sends a `PRIVMSG` to a user

- /identify
  - Should auto authentication fail, you can manually authenticate using this command.

- /setnickservpass
  - Sets the password for use by NickServ.

- /register
  - Usage: `/register <email> <password`
  - Attempts NickServ authetication via a `PRIVMSG`.