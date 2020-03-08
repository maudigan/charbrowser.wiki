# Configuration
The configuration is managed with the config file. It is in the include folder and by default it is named config.template. You rename this file to congif.php as part of the [installation process](./Installation#installation). The file is written in PHP and requires some basic coding knowledge to modify. Modifications to this file are uncommon, but when installing an update you should always compare your existing config.php to the new congif.template to see if things have changed.

## Database Settings
Settings these four variables allows the CharBrowser to connect to your database. The database account should have SELECT and UPDATE privileges. UPDATE can be skipped if the Character Mover tool is disabled. You should always limit the permissions to only what is required.

	$cb_db     =   "peq";
	$cb_host   =   "localhost";
	$cb_user   =   "";
	$cb_pass   =   "";

## General Settings 

	$numToDisplay = 25 ;//search results per page                 
	$highlightgm  = 1  ;//highlight GM inventories 0=off 1=on
	$blockbazaar  = 0  ;//disable bazaar 0=on 1=off     
   
## Title Settings
These govern the graphic title on the index.php page, and the page title itself. The graphic title works best when you have GD installed on your server. 

	$mytitle      =    "Character Browser"; 
	$subtitle     =    " • Be Nosey";

## API Settings
You can request any page in the charbrowser as JSON data. It is not raw data; it is the same calculated data displayed when you view the page as HTML. To access the JSON data include an "api" GET parameter. It does not need to hold value. It just needs to be set, E.G. http://mysite.com/charbrowser/character.php?char=Athrogate&api

If this setting is not present it behaves as if it is disabled.

	$api_enabled = false;

## Graphic Title Settings
The following 5 settings are for the graphic title image(title.php) displayed on index.php. If you have freetype installed you use a fontname from the ./fonts directory. If you dont have freetype installed, use a fontname from the ./fontsold directory. Don't include the file extension. Contact your system admin or use php_info() to find out if you have freetype. If you don't have freetype fontsize will not be changable.                                     

	$titlefont     =    "colchester";  
	$titlefontR    =    "35";
	$titlefontG    =    "35";
	$titlefontB    =    "1"; 
	$titlefontsize =    "45";

## Item Stats View
The following setting determines what the item stats look like when you inspect an item. If you set this to 0 it will use the legacy EverQuest style. If you set this to 1 all the stats are displayed in a list, this works well on servers with complex items.

	$itemstatsdisplay = 0;  

## Soft Deleted Characters
A character can be deleted by setting his deleted_at column in the peq database with a timestamp. If you set this value to 0 those characters will not be displayed in magelo--they'll not exist basically. If you set this value to 1, the character will show up in search with "DELETED" by their name, and their profile will be viewable but will also have "DELETED".

	$showsoftdelete = 0;  

## Character Mover Settings
The character mover allows a user to basically teleport their character to a safe spot you have defined. This is used for convenience and for stuck characters. They must be logged out to use this. 

These settings turns the character mover off and on, and allows you to set the locations you want them teleporting to. Set blockcharmove to "1" to disable. The rows, e.g. `'nexus'   => array( 'x' => 0, 'y' => 0, 'z' => 0 ),` take the format of `'<zone short name>'   => array( 'x' => <target x>, 'y' => <target y>, 'z' => <target z> ),` where zone short name is the zone you want the user to be able to teleport to, and target x, y and z are the coordinate set you want them sent to. To remove zones just delete the entire row of text. To add just copy and paste a new row, then modify the 4 values. The last row/zone technically doesnt need a comma at the end but it doesn't hurt and leaving it reduces the chances of messing it up in the future so make sure the row ends with a comma.

	$blockcharmove = 0; //disable charmove 0=on 1=off
	$charmovezones = array(
	  'nexus'   => array( 'x' => 0, 'y' => 0, 'z' => 0 ),
	  'oot'     => array( 'x' => 1, 'y' => 1, 'z' => 1 ),
	);  


## User Permissions
User permissions determine if a users information is shared publicly based of of how they've setup their character via `/role`, `/anon` or optionally a quest NPC. There are 6 profile types: PUBLIC, PRIVATE, GM, ROLEPLAY, ANON and ALL. They are set in descending order of precedence. Additional information on how users can interact with this system, how the profile type for each character is determined and how to setup the Quest NPC can be found in the [User Permissions Section](./User-Permissions#user-permissions) .

You cannot add/remove permission rows in this section (like you can with the character mover). These profile types are static and would require greater modification to the code to add new profile types. You can only change the 1’s and 0’s, otherwise what you see is what you get.

The profile type starts with a row like this: `'ALL' => array(` and ends when the next profile type starts. Within the profile type there are individual options that represent various optional aspects of the CharBrowser, e.g., `'inventory'         => 0,` determines if the inventory is visible for the profile under which you find it. A "0" allows the item to be visible, "1" hides the item from public view.

	$permissions = array(
	'ALL' => array( 
		 'inventory'         => 0,`// view the characters entire inventory page
		 'coininventory'     => 0, // view the coins in the characters inventory
		 'coinbank'          => 0, // view the coins in the characters bank
                 'coinsharedbank'    => 0, // view the coins in the characters shared bank
		 'bags'              => 0, // view the bagslots the characters inventory
		 'bank'              => 0, // view the characters bank
                 'sharedbank'        => 0, // view the shared bank
		 'corpses'           => 0, // view the characters corpses
		 'flags'             => 0, // view the characters quest/progression flags
		 'AAs'               => 0, // view the characters alt abilities
		 'factions'          => 0, // view the characters factions
		 'advfactions'       => 0, // view the characters detailed factions (with breakdowns)
		 'skills'            => 0, // view the characters skills
		 'languageskills'    => 1, // view the characters language skills 
		 'keys'              => 0, // view the characters keyring
		 'signatures'        => 0), // enable disable the signature tool for this profile
	'ROLEPLAY' => array(
		 'inventory'         => 0,
		 'coininventory'     => 0,
		 'coinbank'          => 1,
                 'coinsharedbank'    => 0,
		 'bags'              => 0,
		 'bank'              => 1,
                 'sharedbank'        => 0,
		 'corpses'           => 0,
		 'flags'             => 0,
		 'AAs'               => 0,
		 'factions'          => 0,
		 'advfactions'       => 1,
		 'skills'            => 0,
		 'languageskills'    => 1,
		 'keys'              => 1,
		 'signatures'        => 0),
	'ANON' => array(
		 'inventory'         => 0,
		 'coininventory'     => 1,
		 'coinbank'          => 1,
                 'coinsharedbank'    => 0,
		 'bags'              => 1,
		 'bank'              => 1,
                 'sharedbank'        => 0,
		 'corpses'           => 1,
		 'flags'             => 1,
		 'AAs'               => 1,
		 'factions'          => 1,
		 'advfactions'       => 1,
		 'skills'            => 1,
		 'languageskills'    => 1,
		 'keys'              => 1,
		 'signatures'        => 0),
	'GM' => array(
		 'inventory'         => 0,
		 'coininventory'     => 0,
		 'coinbank'          => 0,
		 'bags'              => 0,
		 'bank'              => 0,
                 'sharedbank'        => 0,
                 'coinsharedbank'    => 0,
		 'corpses'           => 0,
		 'flags'             => 0,
		 'AAs'               => 0,
		 'factions'          => 0,
		 'advfactions'       => 1,
		 'skills'            => 0,
		 'languageskills'    => 1,
		 'keys'              => 1,
		 'signatures'        => 0),
	'PUBLIC' => array(
		 'inventory'         => 0,
		 'coininventory'     => 0,
		 'coinbank'          => 0,
                 'coinsharedbank'    => 0,
		 'bags'              => 0,
		 'bank'              => 0,
                 'sharedbank'        => 0,
		 'corpses'           => 0,
		 'flags'             => 0,
		 'AAs'               => 0,
		 'factions'          => 0,
		 'advfactions'       => 1,
		 'skills'            => 0,
		 'languageskills'    => 1,
		 'keys'              => 0,
		 'signatures'        => 0),
	'PRIVATE' => array(
		 'inventory'         => 1,
		 'coininventory'     => 1,
		 'coinbank'          => 1,
                 'coinsharedbank'    => 0,
		 'bags'              => 1,
		 'bank'              => 1,
                 'sharedbank'        => 0,
		 'corpses'           => 1,
		 'flags'             => 1,
		 'AAs'               => 1,
		 'factions'          => 1,
		 'advfactions'       => 1,
		 'skills'            => 1,
		 'languageskills'    => 1,
		 'keys'              => 1,
		 'signatures'        => 0)
	);


## Advertisement Banner
Whatever is in this variable gets displayed at the top of the page, embedded in the HTML, immediately below the page header on every page. The intent of this is to make it easy for your to add advertisement support (so long as its html/js) but it can be used for other things. On the [demo site](http://charbrowser.mqemulator.net/bazaar.php) I use it to add a download button on every page.

	$adscript = "";
   
When setup it would look something like this:   

	$adscript = "<a href='SiteISwearIveNeverBeenTo.com'>Want a bigger penis?!?</a>";

## External Links
There are several links that link out to view items/spells on an external site. By default they point to MQEmulator but you can direct them to most other sites including your own. 

The links are templates where the items within the curly braces are replaced with the id of the item being requested. Above each link type there is a description of which curly brace values are available for that link type. 

	//a link to an item using the item id 
	//{ITEM_ID} - The ID of the item
	$link_item = "http://mqemulator.net/item.php?id={ITEM_ID}";

	//a link to a spell using the spell id 
	//{SPELL_ID} - The ID of the spell
	$link_spell = "http://mqemulator.net/spell.php?id={SPELL_ID}";

	//a link to a zone using a shortname or id 
	//{ZONE_SHORTNAME} - The shortname of the zone
	//{ZONE_ID} - The ID of the zone
	$link_zone = "http://mqemulator.net/zone.php?name={ZONE_SHORTNAME}";

	//a link to a map with a text marker on a specific x/y coordinate
	//this is used to show a player where their corpse is 
	//{ZONE_SHORTNAME} - The shortname of the zone
	//{ZONE_ID} - The ID of the zone
	//{TEXT} - The text of the marker on the map (corpse name)
	//{X} - The X coordinate of the marker on the map
	//{Y} - The Y coordinate of the marker on the map
	$link_map = "http://mqemulator.net/map.php?zoneid={ZONE_ID}&poi={TEXT}&poix={X}&poiy={Y}&grid=100";

	//a link to information about a faction using the faction id.
	//{FACTION_ID} - The ID of the faction group
	$link_faction = "http://mqemulator.net/faction.php?id={FACTION_ID}";

## Database Performance
This is used while developing, testing or if you are having performance issues. This will cause the tool to dump an analysis of all the queries on every page. You can use this to get an idea of how long the queries are taking and how you might improve performance(e.g. indexing or tweaking the code). 

You turn this on by removing the "//" characters at the front. Once on you can navigate to any page in the tool that executes a query. At the bottom of those pages you'll find the output of this utility.

**If you turn this on it will be publicly viewable.**

This is OFF, this is how it appears by default

	//define('DB_PERFORMANCE',true);
   
This is ON, this is how it appears by default

	define('DB_PERFORMANCE',true);