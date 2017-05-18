User plugins should be in the ~/.amelia/ folder, such a folder is appended to sys.path then the plugins should be
loaded from ~/.amelia/ameliarc with a simple import.

Consider a file named ~/.amelia/my.py in order to make the bot load the plugin named my.py one would put
in the ~/.amelia/ameliarc file the following sequence of code.

~~~python
# plugin imports.

import my

# irc network handle, such a handle installs the plugins.
def irc_network(server)
    # plugin installations.
    my.install(server)
~~~
**Plugin example**

~~~python
from untwisted.plugins.irc import send_msg
from untwisted.network import xmap
from ameliabot.cmd import command

def install(server):
    xmap(server, 'CMSG', send)
    xmap(server, 'PMSG', send)

@command('@tell person note')
def send(server, nick, user, host, target, msg, person, note):
        send_msg(server, person, note)
~~~

The xmap function binds the event 'CMSG' to the handle named send. The event 'CMSG' means
that someone has sent a msg to one of the channels that the bot is in.

The decorator named command means that the handle named send will be executed only if it is 
an user msg that matches the pattern starting with:

~~~
'@tell person tell'.
~~~

Example

~~~
@tell hafydd "you're a nice buddy."
~~~

Whenever an user that is in a channel that you're in issues that command
the bot will send a private msg to the person whose nick is hafydd.

The event named 'PMSG' means that the bot will reply to private messages as well. So, if an user
sends a private message to the bot and such a private message matches the command pattern then
the bot will send a msg to an user whose nick was specified.

The events 'CMSG' and 'PMSG' are implemented in untwisted as a facility to distinguish between 
prvate messages and channel messages.

It is possible yet to use the irc event named 'PRIVMSG' which matches both private messages and channel messages.

In the command template shown above the arguments 'person' and 'note' that are passed to the command '@tell'
turn into variables that are in the handle scope.

It is possible to implement command templates using regex as follows.

~~~python
from ameliabot.cmd import regcmd

def install(server):
    xmap(server, 'CMSG', send)

@regcmd('@test (?P<arg1>[^ ]+) (?P<arg2>.+)')
def handle(server, nick, user, host, target, msg, arg1, arg2):
        send_msg(server, target, 'The command issued:@%s %s' % (arg1, arg2))
~~~

The name of the groups so defined turn into variables that are in the scope.
In the example above the command wouldn't require '' or "" to enclose arguments that demand spaces. 

Example:

~~~
@test alpha this is cool
~~~

The function named handle would receive arg1 and arg2 as follows.

~~~
arg1:'alpha'
arg2:'this is cool'
~~~
