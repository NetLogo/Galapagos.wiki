## What is Galapagos?

It's a blanket name for web-based versions of NetLogo including Tortoise and Teletortoise. The two projects share both server-side and client-side code, so at least for now they are in this same, single repository.

## What is Tortoise?

see https://github.com/NetLogo/NetLogo/wiki/Tortoise

## What is Teletortoise?

An experimental project where NetLogo runs on a web server and displays in a web browser. Supports multiple users, chat. It may eventually replace HubNet.

Here's a [very old screen shot](https://f.cloud.github.com/assets/161079/4022/feb9e892-42f0-11e2-90bb-951351a7051f.png).

Teletortoise is still in an early stage of development. (And it will probably end up being called something else.)

See also [Tortoise](https://github.com/NetLogo/NetLogo/wiki/Tortoise).

## Try Teletortoise:

[![go_button1.png](https://f.cloud.github.com/assets/161079/4045/c1b9c474-42f2-11e2-81ff-83ffb6402a5b.png)](http://li425-91.members.linode.com:9000)

(not working? complain to [bugs@ccl.northwestern.edu](mailto:bugs@ccl.northwestern.edu))

### Teletortoise instructions

You may choose any user name when you sign in. There are no user accounts. The name you enter serves to identify you in the chat room.

Press the Tab key to cycle between chat mode and issuing NetLogo commands to agents.

The "Wolf/Sheep Predation" model is preloaded. Type `setup` at the observer prompt to initialize it. You might also type commands such as `go`, `repeat 20 [ wait 0.1 go ]`, `set grass? true`, and so forth.

You can also pick any model from the NetLogo Models Library from the menu at the top.

Typing `/help` at the Chatter prompt will tell you what keystrokes are available besides Tab.

Typing `/commands` at the Chatter prompt will tell you what additional commands BizzleBot knows.

# Galapagos developer info

* [[Building and running]]
* [[Interacting with the Linode Server]]
* [[Web Host Survey]]

# Galapagos development team

current: Jason Bertsche, Bryan Head, Robert Grider

past: Seth Tisue, Frank Duncan, Philip Woods

Discussion about development is on the [netlogo-devel Google Group](https://groups.google.com/forum/?fromgroups#!forum/netlogo-devel).

Galapagos, Tortoise, and Teletortoise are all part of NetLogo which is open source software. Participation from interested open source contributors is very much welcome.

Development work is partly under the umbrella of the NSF-funded [InquirySpace](http://concord.org/projects/inquiryspace) project with our partners Concord Consortium and KCP Technologies.

# Previous Influences

* [Seth Tisue's Wolf](https://github.com/SethTisue/Wolf)
* [Philip Woods's node.js Web Client](https://github.com/NetLogo/NetLogo-Web-Client)
* [NetLogo](https://github.com/NetLogo/NetLogo)