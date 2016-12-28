## Introducing **A.R.S Etiquette**.
  
**Not Proper:**
```
.auto &.give {params}={role:{params}}
```
  
**Proper:**
```
.auto &.give {params}=
{role:
   {params}
}
```
The reason we've added Etiquette to A.R.S is to help people understand easily.  
When rules get super long and you've got it all crammed into a single line  
It can look daunting, and even steer people away from using our system.  
So, Practice proper A.R.S Etiquette and you will notice a big difference!
  
  
Ok now let's look at the trigger section.  
You want to set this to whatever word/sentence you want Echo to respond to.  
  
  
<b>You can use the {params} key in the trigger to catch their text!</b> 
```
.auto &.giveme {params}=
{role:
   {params}
}{req:Owner}
{notreq:
   {/user} You're not the owner
}
You've assumed the role {params}
```