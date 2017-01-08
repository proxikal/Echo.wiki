# Locking Profiles to Channels!
> This system is Early Beta! Before using this system  
Make sure to backup your original A.R.S Database using  
.grabars  
  
### The next step to perfection!
> If you are not familiar with A.R.S Profiles than please  
[Learn how Here!](https://github.com/proxikal/Echo/wiki/A.R.S-Profiles)  
  
### Step 1
> Alright, you have the profile already made, now let's lock that bad boy  
To a channel of your choice. Go into the channel (**Can't Be your main channel**)  
And now type: **.lockprofile profilename**
  
Now in that channel when you type the A.R.S Commands, you will be targeting the profile.  
Not your main A.R.S.  
  
## Information & Bugs
> What his system is meant for is to link multiple a.r.s profiles to different channels.  
Be default every channel is linked to your main A.R.S DB. And General will **Always** be
linked to your main A.R.S DB.  
  
**Example 1:** Say you have a rule in **general** that you don't want in channel: **gaming**  
You can create a blank A.R.S Profile and than lock it to **gaming** which means the rule from **general**  
is no longer available in **gaming** unless you add it to that channels locked A.R.S Profile. 
  
## Commands list (as of now)
```php
.lockprofile profilename  // Locks the profile to a channel.
.checkprofile             // Checks to see if a profile is locked to a current channel.
.unlockprofile            // Unlocks a profile from your channel, and re-locks the default A.R.S
```