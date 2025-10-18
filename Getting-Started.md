To get started, run the installer script on a local computer:
```bash
wget run https://github.com/Mallowwww/CCHTTP-for-CCML/raw/refs/heads/main/installer.lua
```
It will let you choose between several different distributions, including the option to install all available files.

The following sections will help you get started with each of the services offered by CCHTTP:
# Client
The client distribution comes with APIs for interacting with other CCHTTP-compatible computers, as well as the CCSurf web browser. It also comes with Craftium, an API for making browser windows from CCML data.
### CCML
CCML is the programming language behind CCHTTP web pages. It's similar in some ways to HTML, but is not directly compatible with it.CCML works using Basalt2's XML parser. Therefore, if you want to learn how to make interactive elements, then your best bet is the Basalt2 wiki. I'll give a quick overview of how to use basic elements here, however, as well as any changes to the spec made by CCML.

Here is an example website:
```xml
<env>{ textVariable = "Hi there!" }</env>
<label text="${textVariable}" width="{parent.width}"/>
```
Notice that, to access a variable in scope, you use the `${}` format, and to access an element's entries, you use `{}` instead. The dollar sign tells Basal2 to get the value from the environment rather than the element.

CCML also enables scripting by setting functions as variables in the environment table:
```xml
<env>{ myFunc = function(self) self:setBackground(colors.yellow) end }</env>
<button onClick="myFunc" text="Click me!" />
```
Notice that you don't need to put curly braces around the function name. As well, the onClick function provides the clicked element as a parameter, allowing you to change that element. There also exists a `getElement(id)` function that lets you find an element with a given ID and call Basalt2 methods on it.

Here is a list of all available environment variables provided by default:
```lua
env = {
    frame, -- the current browser frame
    os = { ... }, -- some helpful os functions, but not all
    sleep,
    keys, -- keyboard information
    colors,
    colours,
    pairs,
    tostring,
    type,
    error,
    textutils,
    getElement, -- function that returns an element with a given ID, or nil if it doesn't exist
    redirect, -- if available in the browser, a function that redirects to a new URL
    dns, -- if available in the browser
    http, -- if available in the browser
    cchttp, -- if available in the browser
    statusCode, -- if available in the browser
}
```
There is also code to check for a `onStart()` function that you can define in the environment. If it exists, it is called with no parameters just before the frame is sent back to the browser.
### Craftium
To start a Craftium instance, pass it a new blank frame from Basalt2, the CCML data you want to render, and optionally CCHTTP and HTTP objects (not including these objects disallows their use by the website). Setting the background and foreground colors will set the defaults, not override the website's colors.
```lua
local craftium = require("craftium")
local widget = mainFrame:addContainer()
    :setWidth("{parent.width}")
    :setHeight("{parent.height}")
    :setBackground(colors.white)
    :setForeground(colors.black)
craftium.startInstance(data, widget, cchttp, http)
```
### CCHTTP
If you know the ID of the computer you want to connect to, you can use CCHTTP to send requests directly.
```lua
local cchttp = require("cchttp")
-- parameters:                Host ID  Port  Data  Endpoint  Method  Timeout
local result = cchttp.request(3,       80,   nil,  "/",      "GET",  5)
```
`request()` will return an object including a body (the data sent back), a table of headers, and the status code.
### DNSAPI
If you do not know the ID of the computer you want to send a message to but you *do* have a CCHTTP URL, then you can use the DNSAPI to resolve that ID.
```lua
local dns = require("dnsapi")
local addr, err = dns.lookup("example.com", 5)
-- Then you can connect to the correct computer
```
Note: CCHTTP does not automatically find an available DNS server. You can set the ID of the server you use with the setting `networking.dns`. You can also search for an available DNS server using `dns.findDNS()`, which will return the id of the first DNS server to respond.
### CCSurf
CCSurf is a straightforward, minimal browser meant to act as the bare minimum for working with CCML websites.
<img width="635" height="368.5" alt="image" src="https://github.com/user-attachments/assets/fc619ce0-9230-4b65-8d17-fe2b6b780089" />

In the toolbar, there is:
- An indicator (for knowing if you are connected, disconnected, or trying to connect to a server)
- A bookmark button (Saves that page and loads it up on startup)
- The address bar (for inputting URLs, e.g. cchttp://example.com)
- The "go" button (For attempting to connect to a website)
- The exit button (for quitting the program)
The rest of the screen is reserved for the currently loaded website.

CCSurf currently supports 3 protocols:
- cchttp -> for in-game websites
- http -> for websites hosted on the internet (not compatible with normal HTML websites)
- file -> for ccml files loaded on disk
# Web Server
The `cchttp-server` module lets you start an in-game web server that listens through CCHTTP.
```lua
local cchttpserver = require("cchttp-server")
local app = cchttpserver.new(80)
local directory = "/cchttp/server"

app:listen("/echo","GET",function(pack)
    return {body=pack.body,contentType="text/plain", status=404}
end)

app:listen("/post","POST",function(pack)
    print("MSG:",pack.body)
end)
```
If an endpoint returns data, it should be a table with a body, a contentType, and a status. Typically status 200 means the operation was successful, 404 means a resource didn't exist, and 500 means something went wrong with the server code.

Endpoints can also contain wildcards, meaning you can handle an entire branch of pages with one function.
```lua
app:listen("/*", "GET", function(pack)
    print("Any endpoint other than \"/\" will hit this function")
end)
```
Note: if you want to override a wildcard with a specific branch (e.g. you want to disallow a folder from being accessible) then put its definition *before* the wildcard function.
# DNS Server
The final distribution is the DNS server. The only thing you need to customize is the `lookup` file which contains a table linking domain names to computer IDs. You can change this file while the server is running and it will change immediately.

Note: Currently it always looks for the `lookup` file in `/lookup` rather than the running directory, so make sure to place it in the right spot.