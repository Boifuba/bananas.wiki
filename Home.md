This module was created with a set of tools that I use in my games. It is focused on text commands in the format:

``/command |*args*|``

The commands are listed below with their features and functionalities.

# dodge
<br><br>
<br>

<p align="center">
  <img src="https://user-images.githubusercontent.com/21176804/212767031-2fdeb480-465b-4fe3-b4fb-7e05a8ec7d67.png"/>
</p>

<br><br>
<br>


The `/dodge` command displays possible dodge maneuvers in the chatlog. These maneuvers are based on the official rules and your players don't need to add anything to the bucket. Whenever they want to access the maneuvers, they can simply type /dodge in the chat and the screen will appear available to them.

The player must select their character and choose an option. More than one player can choose without problems if someone has clicked before. This avoids having to call the function every time during a combat.
<br>
<br>


# has
<br>
<br>


The /has command searches the player's inventory for a given item, returning the name of the person who owns the item, the number of items they have, and the number of items the group has.

To use the command, select all tokens you want to search for items and type:
<br>
`/has Item name`
<br><br>
<p align="center">
  <img src="https://user-images.githubusercontent.com/21176804/212768560-e935d28e-9359-4a1c-a243-7492336b9d34.png"/>
</p><br><br>
The functionality is case-sensitive (I intend to adjust this soon) and if the item name is composed of two words, you can only type the first name of the item.
<br>
/has Healing Potion
/has healing
<br>
<br>

# skill

<br><br><br>
The `/skill` command is a quick way to check which of your players possess a specific skill, to request a quick test, or to remember who has the skill. For example, if the Game Master (GM) wants the players to perform a Survival test, they can simply type in the chat log:
<br>
`/skill Survival`
<br>
This will list all players with skills that begin with "Survival" in the name. The list will come in OTF format. To use it, the player simply selects their character and clicks on the OTF.
<br><br><br>
<p align="center">
  <img src="https://user-images.githubusercontent.com/21176804/212770202-b1343789-bffc-4293-bef9-a66e5a3e6958.png"/>
</p>
<br><br><br>
# odds
<br><br><br>


    <div style="display:inline-block; padding: 0;">
      <img src="https://user-images.githubusercontent.com/21176804/212777734-b3f9efd7-751d-40a7-85d3-ea89c8692721.png" width="200" height="200"/>
    </div>
    <div style="display:inline-block; padding: 0;">
      <img src="https://user-images.githubusercontent.com/21176804/212777771-dc21c2df-6693-46fe-96d9-f05e1dd4ab8d.png" width="200" height="200"/>
    </div>
</div>



The /odds command is a useful tool when your players ask you a question and you need to roll randomly to determine if something will happen or if it exists. For example:

"Game Master, is there a screwdriver in this room by any chance? Or, what is the chance of an attack happening here?"

To use the command, simply type /odds <args>. For example:

If you want something to have a 70% chance of happening, type:

/odds 70

An image will appear in the chat indicating the success or failure.

Note: In the future, I plan to add an option to return text only or change images.