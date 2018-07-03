# User Permissions
Once you've [configured](./Configuration#configuration) CharBrowser's permissions, some information, such as the bank items, may or may not be shown based on how you've configured the tool. A character can view that configuration by viewing the [settings.php](http://charbrowser.mqemulator.net/settings.php) page. They can then choose which set of permissions their character is subject to by setting their `/roleplay` or `/anon` settings while logged into the game. 

## Public/Private Settings (recommended)
There are scenarios where a character might like to be anonymous but also have their CharBrowser profile viewable. You can allow this by leveraging quest globals. There are two permission types other than Anonymous and Roleplay: Public and Private. These two profiles can be selected for a character by setting the `charbrowser_profile` quest global for that specific character. It’s recommended that you use this system but it is not required for the utility to function.

If the characters `charbrowser_profile` quest global in your database is set to "1" the PUBLIC profile will be used; a "2" will use the PRIVATE profile. These two profile types trump all other profile types. If the characters `charbrowser_profile` is set to any other value, or not set at all, then the default roleplay/anon/gm profiles will be used. You can manage this quest global in whatever way you like, e.g. from a web portal, but it's assumed you will use a quest file. A quest file ensures the person setting the value has permission to log into a the target character/

### Setup
* Create a new NPC and have it spawn in an accessible location. 
* Write a Perl or Lua quest that modifies the `charbrowser_profile` global. [See Example](./User-Permissions#example-permission-quest-perl)
* Attach the quest file to your NPC.
* Direct your users to ‘Hail’ your NPC so they can follow the quest to toggle their quest global.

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

### Scripting Help
Additional information on how to implement and/or modify this quest can be found in the [Perl API](https://github.com/EQEmu/Server/wiki/Perl-API#how-perl-quests-are-loaded) section of the EQEmu wiki. The linked section describes where to place the Perl script and how to name it. Browse around on the rest of that page for additional information on writing a custom implementation. If Lua is desired instead (things are moving in that direction) there is a [Lua API](https://github.com/EQEmu/Server/wiki/Lua-API) as well.

## Permission Determination

Figuring out which permission profile will be used for a character can be confusing. It’s a straight decision tree where the first encountered positive hit is enforced in the order: Public, Private, GM, Role Players, Anonymous and then all others characters. This may make it clear: 

![](http://mqemulator.net/images/charbrowser_permissions_new.png)