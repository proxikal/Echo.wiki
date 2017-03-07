# Are you A Developer?
### Echo can send your guild object, channels, roles & members to any site!
That's right, you can have a full fledged members list on your page.  
Along with roles, channels. You could basically create your own manager.  
And keep it 100% updated using Echos A.R.S System and the **{Events}** Keys.  
  
**Example Below:**  
  
Alright what we're going to do is have echo update the members to any site.  
For this example we will use **localhost**
**First Step:** You will want to make a **.php** file.  
In the file you want to make the file that catches the objects and than stores it.  
For this example we are simply saving the files to a .json in a directory.  
  
**PHP File**: Name it *collection.php*  
```php
<?php
$json = file_get_contents('php://input');
$srv = json_decode($json);

if(isset($_GET['gid'])) {
	if(! file_exists("Test/".$_GET['gid'])) {
		mkDir('Test/'.$_GET['gid'], 0777);
	}
}
if($_GET['id'] == "guild") {
	$myfile = fopen('Test/'.$_GET['gid'].'/guild.json', "w") or die("Unable to open file!");
	fwrite($myfile, json_encode($srv, JSON_PRETTY_PRINT));
	fclose($myfile);
	// echo "Guild object has been saved to your PC.";
}
if($_GET['id'] == "channels") {
	$myfile = fopen('Test/'.$_GET['gid'].'/channels.json', "w") or die("Unable to open file!");
	fwrite($myfile, json_encode($srv, JSON_PRETTY_PRINT));
	fclose($myfile);
	// echo "Channel object has been saved to your PC.";
}
if($_GET['id'] == "members") {
	$myfile = fopen('Test/'.$_GET['gid'].'/members.json', "w") or die("Unable to open file!");
	fwrite($myfile, json_encode($srv, JSON_PRETTY_PRINT));
	fclose($myfile);
	// echo "Members object has been updated to your PC.";
}
if($_GET['id'] == "roles") {
	$myfile = fopen('Test/'.$_GET['gid'].'/roles.json', "w") or die("Unable to open file!");
	fwrite($myfile, json_encode($srv, JSON_PRETTY_PRINT));
	fclose($myfile);
	// echo "Members object has been saved to your PC.";
}
?>
```
Alright now that you have your **Landing Page** Created let's move to Echo.  
**A.R.S Step #1:** Setting the main command up.  
```
.auto pform={init}
   {protect}
   {json|members:
      http://localhost/collection.php?id=members&gid={guild|id}
   }
```
**Notice:** Echo will respond with any errors  
He will also respond if you have it setup in the .php file to echo a repsonse.  
If you don't echo a response, Echo will not post anything.  
**A.R.S Step #2:** Linking the A.R.S To Events  
*Member Join Event*
```
.auto jnevnt={init}
   {protect}
   {Event:Join}
   {ars:
      pform
   }
```
*Member Leave Event*
```
.auto lvevnt={init}
   {protect}
   {Event:Leave}
   {ars:
      pform
   }
```
*Member Update Event*
```
.auto updevnt={init}
   {protect}
   {Event:MemberUpdate}
   {ars:
      pform
   }
```
**Alright that's it**!  
You don't have to do ANYTHING! Echo will detect the Event keys  
And act accordingly. You can only have **One of Each Event**  
Now when someone Joins, Updates or Leaves your server  
Echo will send the updated Members list to your page.  
You can do this with roles, channels. Or just send the  
Entire Guild object through, which has channels, roles, members inside.  
  
**List of All the JSON Form Post Rules:**  
```
{json|guild:http://link.to/yourpage.php?id=guild&gid={guild|id}}  
// Sends a json object of your entire guild.  
// This includes roles, members & channels.  
{json|members:http://link.to/yourpage.php?id=members&gid={guild|id}}  
// Sends a json object of just your members.  
{json|channels:http://link.to/yourpage.php?id=channels&gid={guild|id}}  
// Sends a json object of just your channels.  
{json|roles:http://link.to/yourpage.php?id=roles&gid={guild|id}}  
// Sends a json object of just your roles.  
```