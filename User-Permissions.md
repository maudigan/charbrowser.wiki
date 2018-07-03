# User Permissions
Once you've [configured](https://github.com/maudigan/charbrowser/wiki/Configuration) CharBrowser's permissions, some information, such as the bank items, may or may not be shown based on how you've configured the tool. A character can view that configuration by viewing the [settings.php](http://charbrowser.mqemulator.net/settings.php) page. They can then choose which set of permissions their character is subject to by setting their `/roleplay` or `/anon` settings while logged into the game. 

There are scenarios where a character might like to be anonymous but also have their CharBrowser profile viewable. You can allow this by leveraging quest globals. There are two permission types other than Anonymouse and Roleplay: Public and Private. These two profiles are selected by adding a quest file that user's can interact with to set the `charbrowser_profile` quest global. 

If this value is set to "0", then the default roleplay/anon profiles will be used. If the quest global is set to "1" the public profile will be used, and a "2" uses the private profile. You can manage this quest global in whatever way you like, but it's assumed you will use a quest file.

### Example Permission Quest (perl)

	sub EVENT_SAY 
	{ 
	
	   if($text=~/Hail/) 
	   { 
	      quest::say("Welcome traveler! Is there anything I can do for you?"); 
	      $client->Message(4,"If you would like to set the permissions on your character profile simply say [public] or [private]. If you would like the server to handle your privacy settings say [default]."); 
	   } 
	
	   if($text=~/public/) 
	   { 
	      quest::setglobal("charbrowser_profile", 1, 0, "F"); 
	      $client->Message(4,"Your profile is now set to public!"); 
	   } 
	
	   if($text=~/private/) 
	   { 
	      quest::setglobal("charbrowser_profile", 2, 0, "F"); 
	      $client->Message(4,"Your profile is now set to private!"); 
	   } 
	
	   if($text=~/default/) 
	   { 
	      quest::setglobal("charbrowser_profile", 0, 0, "F"); 
	      $client->Message(4,"Your profile is now set to the server default!"); 
	   } 
	
	}

### Permission Determination

Figuring out which permission is used can be confusing. Public and Private take precedence, followed by GM, Role Players, Anonymous and then all others. This may make it clear: 

![](http://mqemulator.net/images/charbrowser_permissions_new.png)