Let's create a simple battle system to start. We will add more features later.

## Stats
The player character has the following stats at level 1:
Name: TEST[^1]
Level: 1
HP: 20
MP: 5
Strength: 3
Defense: 5
IQ: 6
Willpower : 6
Agility: 6
Luck: 6
Karma: 0

### Stat Explanations
HP is the standard hit points.
MP is "magic points", as is usual in an RPG
Strength determines the strength of physical attacks; IQ determines the strength of magic attacks
Defense determines how well a physical attack can be taken; willpower determines how well it can be withstood
Agility is speed and accuracy 
Luck effects item drop rates and other side effects 

### Equations
When a player or enemy goes to attack, whoever has the highest agility goes first. If the agilities are equal, they draw random numbers until one is higher.

Let $s_{u}$ for a stat $s$ be the user's offensive stat (magic or physical) and $s_r$ be the receiver's defensive stat. Let $b$ be the base power of the attack

The equation for how much damage is taken is:
$$\text{damage} = \frac{b s_{u}}{(1-w)s_{r}} + 1$$

rounded down, where $w$ is the weakness modifier for the enemy to the specific attack or elemental type. We will define these by hand for each enemy. Negative $w$ means the attack is resisted, zero w means it is neutral, and a w between 0 and 1 means the enemy is weak to the attack.

Let $l_u$ be the player's agility and $l_r$ be the enemy's. 
The equation for accuracy of a move is:
$$\text{accuracy} = \text{move \; accuracy} - \frac{l_{u} - l_{r}}{3}$$
and resets to 1 if the right-hand-side is negative.

Every move has a base accuracy.

Flee equation:
$$\text{Flee} = .99 - \frac{l_{u} - l_{r}}{2} + \frac{Luck}{100}$$

## Fight Simulation
We are going to create a battle room that can be entered by pressing 7 in the overworld. The battle room will have a menu and enemy sprite. You handle the objects. For the enemy, we will use Fleyeball.

Enemies have their own level. Fleyeball will be level 1, and let's give it all 1s for every stat to start except HP, which will be 6. 

The main menu of the battle will have two options: FIGHT and Flee 
If FLEE is unsuccessful, then a message "Unsuccessful!" will appear and the enemy will take their turn. If it is successful, it will say "Successfully fleed!", the room will fade out and the player returns to their position on the overworld. 

A random number between zero and 1 will be generated, and if it is lower than the flee equation, the flee is a success.

If BATTLE is selected, four options appear:
1. Attack 
2. Skills 
3. Summon 
4. Item

For now, let's leave skills, summon, and item unselectable and greyed out for simplicity.

Attack has a base power equal to 3L + 1, where L is the player's level. 

Fleyeball will have no weaknesses to start.

#### Fleyeball Moves 
25% of the time the dialogue will say "Fleyeball stared intently."
15% of the time it will say "Fleyeball is transfixed."
60% of the time, Fleyeball will select an attack.

### Attacks
We want to define a database of attacks. For now, let's just define two:
1. basic attack [^3]
2. Lazer Beam

Laser beam has an elemental flavor of "melon" (air)[^2] . It has a base power of 2L, where L is Fleyeball's level. It uses the IQ/Willpower stats. When it is used it will say "[User] fired a laser!" and it's odds of being a critical hit (doing double damage) are 1% * User's luck

[^1]: We will change this later

[^2]: IMPORTANT: Elements are called "flavors" in this game.

[^3]: Basic attack will not be named explicitly in-game. It is the player's attack, and when it is used it just said "[Player Name] attacked!" It has a chance of dealing a critical hit equal to 600/User's luck
