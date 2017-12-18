We have limited content that allows donators to have special access to on their owned servers.  
Things such as: `Using javascript inside Echo ARS`, Take and give multiple roles in one rule!  
We are constantly growing the donation content to make sure Echo survives!  
  
  
## Give multiple roles
We allow up to 3 roles to be given at a single time with this new key:
  
```
.auto .give={init}
   {role}
   Role 1,
   Role 2,
   Role 3
   {/role}
```
  
### Take multiple roles
We allow up to 3 roles to be taken at a single time with this new key:
  
```
.auto .give={init}
   {take}
   Role 1,
   Role 2,
   Role 3
   {/take}
```

## Javascript Integration
Javascript allows Echo to go so much further, and the fact that you can interchange data between the ARS and Javascript makes the entire thing even better.  
We have a bunch of preset variables and functions to make sure you can interact with Echo and Discord to the fullest extent possible!  
  
## Database Manipulation
Yes! You can fully manipulate Echo DB's through Javascript. AND there's some neat tricks that may surprise the coder side in you!  
  
### Initiating Javascript inside of the ARS
You can intertwine ARS Inside of Javascript, and much more!  
```
.auto .tst={init}
#js >>
   /* Javascript code here */
>>
```
The above code is the start of a beautiful thing...it allows javascript to be ran inside Echo ARS.  
And if you keep reading we can show you how to inherit a response to send to Discord.  
  
## Inherit Response over to Discord
```
.auto .tst={init}
#js >>
   var msg = "Welcome to the world " + Username;
   resp = msg;
>>
```
the `resp` variable is preset to be carried over to Echo.  
to replace the entirety of the javascript block.  
  
### Echo Databases inside javascript
First: You needto create a database with Echo  
DB Name: `Ticker`  
You can change this but you will need to change the dbname inside of the code below  
```
.auto &.guess {params}={init}
#js >>
use Ticker;
var isnum = /^\d+$/.test(Params);
var answer = Math.floor(Math.random() * 6) + 1;
if(isnum == false) {
    resp = "Sorry " + Username + " You need to choose a number between **1** and **6**";
} else {
    if(parseInt(Params) == answer) {
    // They guess the number correctly. Give them a tick!
        if (Ticker.hasOwnProperty(UserID)) {
            var t = parseInt(Ticker[UserID]);
            t++;
            Ticker[UserID] = t;
            resp = Username + " You now have " + t + " ticks.";
        } else {
            Ticker[UserID] = "1";
            resp = Username + " You now have a tick!";
        }
    } else {
    // They guess the number incorrectly. Take a tick if they have one.
        if (Ticker.hasOwnProperty(UserID)) {
            var t = parseInt(Ticker[UserID]);
            if(t > 0) {
                // They have a tick to take, do it!
                t--;
                Ticker[UserID] = t;
                resp = Username + " You have lost 1 tick. You now have " + t + " ticks";
            } else {
                // They don't have a tick to take.
                resp = Username + " You have no ticks for me to take...sad";
            }
        } else {
            // They are new to the system.
            Ticker[UserID] = "0";
            resp = Username + " You have no ticks for me to take.";
        }
    }
}
>>
```
This code is a simple <b><u>Guess a number between 1 & 6</u></b><br>
The code will check if the user exists, if not than register the user.<br>
Depending on if they lost or won they will gain or lose a tick.


## Preset Javascript Variables & Functions
There's a bunch of preset variables and functions set to help you along the way!  
These are available inside of javascript  

```
========[ Preset Variables Below ]========
Params - If you have {params} setup in the trigger, this will capture the text.
ServerMembers - JSON Object: Available Members in server
ServerChannels - JSON Object: Collection of Channels in server
ServerRoles - JSON Object: Collection of Roles in server
ServerOwnerID - String: The server owner ID
ChannelID - String: The current channels ID
ChannelTopic - String: The current channels topic
ChannelName - String: The current channels name
ChannelType - String: The current channels type
UserID - String: The current users id
Username - String: the current users name
UserImage - String: the current users avatar hash.
Usernick - String: the current users nickname
UserRoles - Array: list of current users role ids
```
  
```
========[ Preset Functions Below ]========
MemberHasRole(server string, user string, rolename string) - Returns Bool (true or false)
GetRoleID(rolename string) - Returns String of role ID
GetRoleName(roleid string) - Returns String of role name
PostJSON(url string, header string, response bool, json Object) - Returns status if response = true
GetJSON(url string) - returns JSON Object
HasManageServer(user string) - Returns Bool // Checks to see if user has manage server permissions.
UserPerms(user string) - Returns Integer // Discord bitwise permissions
```
# Here's some examples of what you can do..</p>
## Grab Role ID
```
.auto &.gri {params}={init}
#js >>
var id = "";
for (i = 0; i < ServerRoles.length; i++) {
    if(Params == ServerRoles[i].Name) {
        id = ServerRoles[i].ID;
    }
}
if(id != "") {
    resp = "Role ID: " + id + "";
} else {
    resp = "The role "+Params+" doesn't exists. Try again.";
}
>>
```
`USAGE:` .gri Role Name
  
## Get user roles by name
```
.auto .user={init}
#js >>
var roles = "";
for(i = 0; i < UserRoles.length; i++) {
  roles = roles + GetRoleName(UserRoles[i]) + ", ";
}
// Check if the user has any roles.
if(roles != "") {
  resp = Username + "'s roles: ```" + roles + "```";
} else {
  resp = Username + " doesn't have any roles.";
}
>>
```
   
### Collecting information from API Online.
```
.auto &.gif {params}={init}
#js >>
var obj = GetJSON("http://api.giphy.com/v1/gifs/random?api_key=YOURAPIKEY&tag=" + Params);
resp = obj["data"]["image_original_url"];
>>
```
`USAGE:` .gif Keyword