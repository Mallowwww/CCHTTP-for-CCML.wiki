Welcome to the CCHTTP wiki!
### What is CCHTTP?
I forked and created CCHTTP to act as an in-game internet. You can make websites, register domain names, and view those websites all in-game. It also supports HTTP calls, so it's possible to host CCML websites on the real internet.

CCHTTP is not necessarily very useful for singleplayer. Instead, it makes certain aspects of ComputerCraft more accessible for players on a server. If you're techy and know HTML and Lua, you can set up websites for your friends to use. They can range from small games to interfaces for massive in-game machines.

CCHTTP was made for the Landfall-830 server, which has a character system that's easily interacted with via HTTP. For this reason, I allowed HTTP calls for website scripting, allowing us to do actions on computers as certain characters. This does mean you can use any publicly available API with the computers if you so choose.
### What is CCML?
CCML is a pseudo-HTML language built on top of Basalt2's XML parser. Basalt2 is an amazing library for ComputerCraft UI, and comes with the ability to parse UI from XML documents. I extended this functionality to allow Lua scripting *and* UI design over a single document.