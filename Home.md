Welcome to the 22.07SDE05-Dash-to-the-Future2 wiki!

Welcome to Dash to the Future wiki!

This project is created as a practical application during a learning process and not intended to be a full release game in the future.

This is a text-based RPG game that features a playable character that wanders around in an apocalyptic future.
The character can talk to NPC, pick up items, attack zombies, you must try to find the way back to the past or at least a safe haven!

What’s the story idea?

-Door-dash delivery guy ( input based ) <br>
-Delivers to an abandon building and finds it super sketchy with the door slightly cracked and enters home and SENT TO THE FUTURE <br>
-Once in the future he realizes the world is in shambles, there’s aliens everywhere with a hint of zombies. Very few human are left but he must survive at all costs <br>
-First leaves abandoned building and sees a huge sign that says “ all hope is lost, unless you can find the safe haven” <br>
-On this journey to the safe haven, ( Door-dasher ) must overcome many obstacles and battles picking up different items and weapons, meeting different people and reminiscing breaks  along the way <br>
-Depending on different items or weapons in inventory, door-dasher may easily die and end ga for survive to the next battle getting closer to the safe-haven <br>
-Also depending on different characters met throughout the (door-dasher) can gain help and knowledge or be told good luck on your own<br>
-No way of returning to past, must survive this new world <br>
-Secret scientific bunker with portal no one knows about because people always go back rather than sharing this info || player can choose to go back to past or continue game and reach safe-haven to share the news <br>

List of features?

-Move-counter<br>
-User input based name<br>
-inventory <br>
-pick-up items/weapons/heals <br>
-movement <br>
	~N,S,E,W
-NPC interaction <br>
-health gained and lost <br>
-alternate endings <br> 
-critical decision-making<br>
-eliminate zombies <br>

Name of the game?

Dash to the future, A whole new world

Welcome message: Hello (user)! You work for Door-dash. I need you to make a delivery. Please press Enter to continue.
You arrived at the delivery location. The building looks abandoned. Let's check it out. Press Enter to continue.
That's strange. The door is already open. OH NO! What was that? Press Enter to continue.

What are the locations?

Start:   

    Abandoned Building  
		Directions : north - Crossroads,
		Items : CrossBow
                Description: Oops....looks like you got sent to the future. What are you going to do?
                             Looks like you are at the abandoned building. This future world looks like it's in shambles. What happened? Is   
                             there any place safe around here, or any way back to the past?
                             You don't see much around you, but there is a crossbow lying on the ground and a sign reading "Safe Haven". 
                             You can also see a warning sign in one corner that says, "Proceed with caution. There are zombies everywhere."
                             There are also crossroads north of you.                            

	Main Crossroads  
		Directions : west - grocery store,
		Character : Road Warrior
                Description: Looks like you are standing in the middle of the crossroad. It doesn't look too safe out here. You can see 
                             someone close to you, but don't know who that is. There is a grocery store to the west. There is nothing else 
                             in any other direction.

	grocery store  
		Directions: North - abandoned fairgrounds
			      East - Crossroads,
		Monster: Zombie
                Description: Oh no! You encountered a zombie. It might be smart to add that crossbow to your inventory now. 
                             Scenario 1: Yoohoo! You defeated the zombie. Looks like there is abandoned fairgrounds to the north and 
                                         crossroads back to your east. 
                             Scenario 2: Zombie got the best of you. You died!

	abandoned fair grounds 
		Directions : North - Street Pharmaceuticals 
			       South - Grocery Store
			        West - Invasion Woods,
		Item : Spiked Bat
                Description: This place probably used to be up and popping. You see a spiked bat way out in the ground. There is invasion 
                             woods to the west, street pharmaceuticals directly to the north and grocery store, south now behind you.

	Street Pharmaceuticals
		Directions : East - Radioactive Club,
			     South - Abandoned Fairgrounds,
		Item : Duct tape
                Description: Oh look! You are at the Street pharmaceuticals. Looks like all they have is a duct tape. There is radioactive 
                             club to the east.

	radioactive club
		Directions : West - Street Pharmaceuticals,
		Monster : zombie , zombie
                Description: What kind of club is this? Looks like you have encountered 2 zombies. You don't have enough items in your 
                             inventory to kill them both. You are DEAD!

	invasion woods
		Directions : North - Rusty Gun Store,
                             East - Abandoned fairgrounds
		Character : Blake, the Bird Watcher
                Description: Oh, you found yourself in the middle of the woods. You have watched way too many horror films to know what 
                             happens. Push through as fast as you can!
                             Wait, what is that? Someone is watching you from the trees above.
           
	rusty gun store
		Directions : North - Shanty Docks,
			     South - Invasion Woods,
		Item : Gun
                Description: Well, this looks like a useful place. Let's see if they have anything. Oh wait, they have a gun. You definitely 
                             need a gun moving forward. 
                             There is Shanty Docks to the north, and invasion Woods directly to the south.
                             
	Shanty docks 
		Directions : East - Toxic River 			        
                             South - Rusty Gun Store,
		Item : Raft,
		Character : Apocalyptic Sailor
                Description: This is exciting. You see a bunch of rotten rafts. Oh wait, there is a serviceable raft. You can take it to get 
                             to the toxic river to the east.

	toxic river
		Directions : West - Zombie Motel Cave
			        North - Not Deadly Depths
			        East - Boss Room
                Description: Oh man! You must be really thirsty from the long trip. But wait, this stinky water cannot be trusted. 
                             There is Zombie Motel Caves to the west, Not Deadly Depths to the north and the Boss Room to the east. Think 
                             wisely before you proceed!

	zombie motel caves
		Directions : South - Secret Bunker
			        North - Invasion Woods,
		Monster: zombie
                Description: You found yourself at the Zombie Motel Caves. Who do you think you encounter here? Duh - a zombie. 
                             There is a secret bunker to the south.

	Secret Bunker
		Directions : North - Zombie Motel Caves ( Or Could End Game Here ),
		Item : Note
                Description: Well, that looks like a safe place to hide. You can also go back north to the Zombie Motel Caves where you came 
                             from. What is that piece of paper sticking out from beneath the rocks? It is a note that reads, "The future of 
                             safe haven lies in your hands. Take this note to the Safe Haven to save the people and restore peace forever."

        Portal
                Directions : none (game over)
                Description: Oh look, you have made it to the portal. You've successfully gone back to the past. I wish you the best with 
                             door-dashing. Be aware of the abandoned places in the future!

	Not deadly depths
		Directions : none(immediate end game)
                Description: You shouldn't have gone there. You die!

	Boss room
		Directions : (if survive Boss fight) North - Safe Haven,
		Monster: Super Zombie Baby
                Description: Phew! After all that crazy adventure, you made it to the Boss Room. The good thing is, you see safe haven 
                             directly to the north. However, you have to go through the Super Zombie Baby before you make it through to the 
                             other side. Dig through your inventory to find the most destructive weapon!
                             
	safe haven
		Directions : none ( Won Game )
                Description: Congratulations! You have successfully overcome all the obstacles and reached Safe Haven. The people appreciate 
                             your selfless help. You can now have all the happiness you ever imagined.

	infection drive ¿¿
	filthy lake ¿¿
	velociraptor ave ¿¿
	roadkill cafe ¿¿
	parasite diner¿¿
	creepy condos ¿¿
	Hannibal falls ¿¿
	Sickly falls ¿¿

	
	essentials for the game and then build upon
	** Prioritize **


What are the items you can interact with? (Where are they located?)

Crossbow w/ 1 bolt - weapon | crossbowDamage = 51;<br> 
Clorox - future <br>
Spiked bat - 1 time use - weapon | spikedBatDamage = 51;<br>
Pizza - future <br>
Knife - future <br>
Ammo - w/ gun <br>
Gun - weapon | gunDamage = 151;<br>
Potion - future <br>
Duct tape - heal | ductTapeHeal;<br>
Raft - to survive river <br>


What characters are there?

Zombies <br> 
        zombieHealth = 50;
        zombieDamage = 50;

NPC 1 - Road Warrior <br>
Npc 2 - Blake the Bird watcher <br>
Npc 3 - Apocalyptic Sailor <br>

User - input based
       playerHealth = 100;

Boss - Zombie-baby/man
       bossHealth = 150:
       bossDamage = 90;


Technologies for building game? 

Java


This first image is our first rough draft iteration for Dash to the future in basic concept (These are created as an initial draft and does not necessarily reflect a final project)
![2](https://user-images.githubusercontent.com/109391434/195141543-fc955a92-19b6-4547-81a6-c1e9bd583ec5.jpg)

This second image is an advanced version of the game with more rooms, items, and NPC if time allows. (These are created as an initial draft and does not necessarily reflect a final project)
![1](https://user-images.githubusercontent.com/109391434/195141541-84092c6b-7ff7-43cd-abf6-f508e9c6c701.jpg)



