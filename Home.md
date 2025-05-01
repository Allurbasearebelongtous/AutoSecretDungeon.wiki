Welcome to the AutoSecretDungeon wiki!

This phbot plugin allows you to automate the upper and lower secret dungeons.

![image](https://github.com/user-attachments/assets/8d6cb300-f108-4099-a6db-c539df4308d6)


# Guide
- Set Party Leader to name of the party character you want to use.
- set the party number for the number of players required before entering into the dungeon.
- set the max tries. this is used by party leader to check if the party condition is met. each check has 10 second duration so 10 second
give you roughly 16 minutes. Important! if your party is not ready after x amount of tries, you won't be able to enter into the dungeon even if your party is ready. so make sure that this is large enough for your party to gather.
- assign the upper dungeon profile and lower dungeon profile names.
- select either enter upper dungeon or lower dungeon checkbox.
- Set the training area names. by default these are named as such. for more info please see below.
  - Gather spot : this is the waiting spot near Ancient History Scholer NPC. 
  - Buffup spot : this is the training area after entering into dungeon to buff up the chars before moving into hunting spot.
  - Hunt spot : actual hunting spot.
- make sure to press on Save config to ensure everything saved up for future use.


# Manager settings
- make sure return on login and start bot on login is selected.

![image](https://github.com/user-attachments/assets/78fa1da1-b98e-4af1-8442-e4395823e127)

# Profiles

You need two seperate profiles for each dungeon. the reason for this is to have different training areas if you enter into upper or lower dungeons.
You can find two examples here;
https://github.com/Allurbasearebelongtous/AutoSecretDungeon/blob/main/Brontes_QM.AutoLowerProfile.json
https://github.com/Allurbasearebelongtous/AutoSecretDungeon/blob/main/Brontes_QM.AutoUpperProfile.json



# Training areas

![image](https://github.com/user-attachments/assets/f6f85c3f-805a-4a0d-b012-94b591503007) 

![image](https://github.com/user-attachments/assets/6f543997-7c96-4010-b151-4783b3355b81)


As demonstrated above, you need to make sure the training areas you have in the bot matches to the training areas you have in GUI window of the plugin
There are 3 training areas that are auto selected by the plugin through out the automation. so these needs to be set correctly to make sure it works.

Gather spot : This is the final coordinate you get on the walk script to NPC.
It has two purposes. 1 it allows the leader to check the number of players in the area before entering into the dungeon. 2 it contains the script that walks the characters near to the NPC before entering.

You can use the these scripts as example;
https://github.com/Allurbasearebelongtous/AutoSecretDungeon/blob/main/DwToAncientHistoryScholar.txt
https://github.com/Allurbasearebelongtous/AutoSecretDungeon/blob/main/SamToAncientHistoryScholar.txt
make sure the script is assigned in the training area "gather"

Buff spot : This is the safe buffing spot you assign when you enter into the dungeon. after the party leader enters into the dungeon. it waits for 15 seconds to ensure all the buffs are in place. This is to ensure that your chars doesn't dive into death before proper protection first.

Hunt spot : actual hunting area. for your bards, i suggest where the teleportation port is placed for safety, for the actual clerics, i would try to keep them slightly away from the center so they don't get ranged damage from uniques (especially in the upper dungeon)

# Entry condition
you need to make sure there are secret keys in your inventory.
I suggest that you take the keys either from your storage or from the guild.
And would not recommend having more than 10 just incase if you end up dying and losing the keys.
You can modify the bot to take the items from the guild storage or storage as such for example,
![image](https://github.com/user-attachments/assets/6a9f3581-7064-48c1-ac88-d7d5155f96cc)

please note if you are using guild storage like i do make sure you take more than 1 just incase if your guild is accessed by one of your other chars.
 
# Completion
There is no clear exit condition right now. if i get a time will have a look better way to exit. Once the dungeon finishes (30 minutes after) game goes back to the game world. the chars than disconnects. This is to ensure that , everything reset back during LOADING stage and resetting the shard fatigue.


