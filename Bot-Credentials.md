
It is possible to implement plugins that demand some level of security. Ameliabot
implements a built-in plugin for users who have the bot password to login with the bot.

### Login 

The command to authenticate with amelia is as follow.

~~~
@login password
~~~

**The command above works only with private messages.**

Once the user is logged, amelia will keep the user's host in memory. Whenever an user
issues a command that demands to be authentication, amelia will check the user host.


### Plugin example that uses authentication

~~~python
from ameliabot.adm import is_adm
from untwisted.network import xmap
from untwisted.plugins.irc import send_cmd
from ameliabot.cmd import command

def install(server, *args):
    xmap(server, 'CMSG', irc_cmd)
    xmap(server, 'PMSG', irc_cmd)

@command('@irccmd data')
def irc_cmd(server, nick, user, host, target, msg, data):
    # is_adm(host) checks whether the user is authenticated
    # in order to send back to the server the irc command.
    if is_adm(host): send_cmd(server, data)

~~~

The function below.

~~~python
is_adm(host)
~~~

is used to check for the user's authentication. Plugins that demand authentication should use
this function.
