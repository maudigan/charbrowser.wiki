# User Permissions
Once you've [configured](./Configuration) CharBrowser's permissions, some information, such as the bank items, may or may not be shown based on how you've configured the tool. A character can view that configuration by viewing the [settings.php](http://charbrowser.mqemulator.net/settings.php) page. They can then choose which set of permissions their character is subject to by setting their `/roleplay` or `/anon` settings while logged into the game. 

### Public/Private Settings (recommended)
There are scenarios where a character might like to be anonymous but also have their CharBrowser profile viewable. You can allow this by leveraging quest globals. There are two permission types other than Anonymous and Roleplay: Public and Private. These two profiles can be selected for a character by setting the `charbrowser_profile` quest global for that specific character.

If the characters `charbrowser_profile` quest global is set to "1" the PUBLIC profile will be used; a "2" will use the PRIVATE profile. These two profile types trump all other profile types. If the characters `charbrowser_profile` is set to any other value, or not set at all, then the default roleplay/anon/gm profiles will be used. You can manage this quest global in whatever way you like, but it's assumed you will use a quest file.

It’s recommended that you use this Public/Private system but it’s not required. To do so, create a new NPC, or use an existing one and attach a quest file to it that allows the user to modify their own quest global from within the game. An example quest is below.

If you use this Public/Private quest system it’s recommended that you make the default options more restrictive so that a reasonable level of privacy is the default state for users that haven’t setup their characters.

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

Additional information on how to implement and/or modify this quest can be found on the [Perl API](https://github.com/EQEmu/Server/wiki/Perl-API#how-perl-quests-are-loaded) section of the EQEmu wiki. The linked section describes where to place the Perl script and how to name it. Browse around on the rest of that page for additional information on writing a custom implementation. If Lua is desired instead (things are moving in that direction) there is a [Lua API](https://github.com/EQEmu/Server/wiki/Lua-API) as well.

### Permission Determination

Figuring out which permission is used can be confusing. Public and Private take precedence, followed by GM, Role Players, Anonymous and then all others. This may make it clear: 

![](http://mqemulator.net/images/charbrowser_permissions_new.png)