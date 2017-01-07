# Echo + Virus Total!
> Protect your members!  
  
Do you want a safe place to post links? Not have to worry about malicious activity?  
xTech Labs Introduces `Echo + Virus Total` Initiative.  
We're on a mission, To keep your Discord Information where it belongs. With you and ONLY you!  

### Step 1: Links!
What Echo can do is delete every `unknown` link and than use Virus Total to scan.  
If the link comes back safe, Echo will repost the URL and the original Author.  
Echo in return adds the `safe url` to his cache system.  
However if your link is a short url, it will remain in his cache for 1 week.  
And than the link will be considered `unknown` once again.  
Ok let me show you how to make this system.  
 
```php
.auto &http://={init}
{checkurl:
	{/user} Please wait while we inspect your link..
}{whitelist:
	https://yoursite.com,
	https://site2.com
}
```
What we're telling echo to do here is: Check every message that has an `http://` in the Content.  
And than scan the URL using Virus Total!  