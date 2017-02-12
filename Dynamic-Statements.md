> Learn how to use Dynamic statements.  
  
| Pointer  |
| :--:  |
| Params.WordHere |
| ParamsContains.Word |
| Nickname.NameHere |
| NicknameContains.Word |
| Channel.Name |
| Role.Name |
| User.DiscordID |
| Day.Monday? |
  
### Params.*.*?
```php
.auto &.test {params}={init}
Params.Hello?:Hello, {/user}!
Params.Gross?:{/user} I'm not gross!! :(
Response.nil?:I couldn't understand what you said!
```

> Now when you type `.test Hello` you will get the set response etc..  
  
### Nickname.*.*?
```php
.auto &.test {params}={init}
Nickname.Monster Cat?:Your nickname is Monster Cat!
Nickname.Bob?:Your nickname is Bob!
NicknameContains.Hex?:Your nickname contains the word Hex!
```
> Based on what your nickname is you will get a response (if any at all)  
  
### Day.*.*
```php
.auto .test={init}
Day.Friday?:Hey it's Fridat!
Day.Saturday?:Partaaay time!!
```
  
### Hour.*.*
```php
.auto .test={init}
Hour.5?:It's 5am!
Hour.17?:It's 5pm!
Response.nil?:This command is sleeping.
```
  
### Minute.*.*
```php
.auto .test={init}
Minute.15?:It's 15 past x!
Minute.10?:It's 10 past x!
Response.nil?:This command is sleeping.
```

### All the others!
```php
.auto .test={init}
Channel.general?:You're in #general
Channel.NSFW?:You're in the NSFW Channel.
Response.nil?:This room is not supported.
```
  
```php
.auto .test={init}
Role.Member?:You have the Member Role!
Role.Staff?:You have the Staff role!!
Response.nil?:This role is not supported.
```
  
```php
.auto .test={init}
User.12456565656986689?:This will only work for x user with x Discord ID
```