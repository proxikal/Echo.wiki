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
ParamsContains.Me?:Not you, Me!
Params.Gross?:{/user} I'm not gross!! :(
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

### All the others!
```php
.auto &.test {params}={init}
Channel.general?:You're in #general
Channel.NSFW?:You're in the NSFW Channel.
```
  
```php
.auto &.test {params}={init}
Role.Member?:You have the Member Role!
Role.Staff?:You have the Staff role!!
```
  
```php
.auto &.test {params}={init}
User.12456565656986689?:This will only work for x user with x Discord ID
```