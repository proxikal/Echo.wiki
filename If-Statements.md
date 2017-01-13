# Introducing the new If Statments!
Echo now has the power to use (somewhat) complex if statements!  
Before we start I want to make sure you understand `use |`  
**use |** is a way to define what your if statement is looking for.  
Here's a little example. we're going to use my `Discord ID`

```php
use | 146046383726657536
```
Now you can also define multiple users,roles,channels.  
However **you can't mix defines**. meaning you can't have this  
```php
use | USERID | CHANNELID | Role Name
```
The above example will not work, when you're using an if statement  
You're defining the statement itself with `(isuser)` or `(ischannel)`, `(hasrole)`  
So you need to define the proper IDS with the Statement.  

**HasRole** When you're defining a role don't worry, you don't need the id.  
Instead it's the **Case Sensitive** name. Example below:
```php
use | Admin
```
And you can check as many roles as you need example below:
```php
use | Admin | Owner | Developers
```
So if **Bob** Has `Admin` and **Tom** Does __not__, However **Tom** Has `Developers` role.
Echo will respond with the response. If **Bob** and **Tom** Has neither, echo will not respond.  

### If Statement - Restrict command to User(s) (ID Method)
```php
.auto .test2={init}
use | 146046383726657536
{if(isuser):
    {/user} can use this command!
} (else) {
    {/user} doesn't have access to this command.
}
```
### If Statement - Restrict commands to User(s) (Name method)
> This method really isn't safe. People can change their names!  
```php
.auto .test2={init}
use | Proxy
{if(isuser):
    {/user} can use this command!
} (else) {
    {/user} doesn't have access to this command.
}
```
Make sure to __Read above__ to learn how to define multiple users.  
  
### If Statement - If username Contains word(s)  
```php
.auto .test2={init}
use | noob | hex | fudge
{if(user|contains):
    {/user} contains the words in their username!
} (else) {
    {stop}
}
```
   
### If Statement - If nickname Contains word(s)  
```php
.auto .test2={init}
use | noob | hex | fudge
{if(nick|contains):
    {/user} contains the words in their nickname!
} (else) {
    {stop}
}
```
  
  
### If Statement - Restrict command to Channel(s) (ID Method)
```php
.auto .test={init}
use | 265348251266449409
{if(ischannel):
    This command will work!
} (else) {
    {/user} this command is restricted from this channel.
}
```
  
### If Statement - Restrict command to Channel(s) (Name Method)
```php
.auto .test={init}
use | general | lobby | nsfw-room
{if(ischannel):
    This command will work! in this channel!
} (else) {
    {/user} this command is restricted from this channel.
}
```
  
### If Statement - Restrict command to Role(s)
```php
.auto .test3={init}
use | Admin
{if(hasrole):
    {/user} has the role Admin
} (else) {
    {/user} doesn't have the role Admin
}
```
  
### Single lined if statement
```php
.auto .test3={init}use | Admin{if(hasrole):You have the role!} (else) {You don't have the role!}
```