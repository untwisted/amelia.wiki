Irc messages that are based abstracted into commands with arguments. Untwisted irc plugin parsers irc messages
then turn them into events that can be binded to functions. The commands are neatly parsed and their arguments
are given to the handles.

There is below a list of common irc events and an example of the arguments that the handles receive.

~~~
from untwisted.plugins.irc import send_msg
from untwisted.network import xmap

def install(server):
    # When an user sends a channel message.
    xmap(server, 'CMSG', on_channel_msg)

    # When an user sends a private message.
    xmap(server, 'PMSG', on_private_msg)

    # When an user joins a channel that the bot is in.
    xmap(server, 'JOIN', send_welcome)
    
    # When the server issues ping.
    xmap(con, 'PING', on_ping)

    # When an user leaves a channel that the bot is in.
    xmap(con, 'PART', on_part)

    # When the server sends the motd.
    xmap(con, '376', on_376)

    # When there is a NOTICE command coming from the irc network.
    xmap(con, 'NOTICE', on_notice)

    # When an user has sent a private or a channel msg.
    xmap(con, 'PRIVMSG, on_privmsg)

def on_channel_msg(con, nick, user, host, target, msg):
    pass

def on_private_msg(con, nick, user, host, target, msg):
    pass

def on_join(server, nick, user, host, channel):
    pass

def on_ping(con, prefix, servaddr):
    pass

def on_part(con, nick, user, host, chan):
    pass

def on_376(con, prefix, nick, msg):
    pass

def on_notice(con, prefix, nick, msg, *args):
    pass

def on_privmsg(con, nick, user, host, target, msg):
    pass
~~~

The irc events above are the basic ones, for a better description see irc rfc.
