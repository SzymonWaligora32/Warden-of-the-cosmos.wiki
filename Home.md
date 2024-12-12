# Welcome to the Warden-of-the-cosmos wiki!

## Storyline of the game
You are the Warden of the Cosmos, the last line of defence in a universe teetering on the brink of chaos. For centuries, the galaxies thrived in harmony, protected by an ancient force that maintained balance among the stars. But now, an alien armada led by ruthless warlords has emerged from the void, seeking to conquer the cosmos and drain its lifeforce for their own sinister purposes.

As the chosen guardian, you pilot the Astra Sentinel, an advanced spaceship infused with cosmic energy and armed with cutting-edge weaponry. Your mission is clear: hold the line, push back the waves of invading enemies, and confront the alien warlords who threaten the universe.

With each level, you traverse deeper into uncharted galaxies, facing increasingly perilous enemies. At the end of each level, a towering alien boss awaits, wielding devastating powers and commanding their fleet. These battles will test your skills, reflexes, and resolve as the ultimate protector.

The fate of the galaxy rests in your hands. Fight valiantly, Warden. Defend the stars, safeguard the light, and ensure the cosmos remains free from darkness.

## Features and Requirements

### Gameplay Mechanics

**Player**
* Control the spaceship with keyboard (arrows or WASD).
* Shoot projectiles with a cooldown to attack enemies (g to shoot).
* Collect power-ups (e.g., health hearts) with a 50% drop rate from enemies.

**Enemies**
* 3 Enemy types
  * Enemy1: Moderate speed, Moderate health.
  * Enemy2: Slower speed, High Health.
  * Enemy3: Fastest speed, Low health.
* Enemies fire projectiles when in front of the player (on the same Y-axis).
* Enemies will spawn on the right side of the screen and move towards the left side of the screen while moving up and down.
* If enemies reach escape (hit the left side of the screen) the player will lose.

**Boss Battles**
- Three levels, each culminating in a unique boss fight.
- Bosses have 30 HP and a distinctive movement pattern
- Bosses shoot projectiles every second.

**Health System**
* Player starts with 3 hearts displayed at the top-left corner of the screen.
* Taking damage removes one heart, turning it dark.
* Player loses when all hearts are lost.

### UI and Navigation

**Main Menu**
* Title screen with the game logo and 2 buttons: "Level selection" and "Quit Game".
* Level selection screen displays unlocked levels.

**In-Game UI**
* Health hearts at the top-left corner.
* Level Cleared screen with buttons:
  * Next Level (not on the final level).
  * Back to Menu.
  * Quit Game.
* Game Over screen with buttons:
  * Try Again.
  * Back to Menu.
  * Quit Game.
* Pause menu triggered by ESC key:
  * Continue.
  * Restart Level.
  * Back to Menu.
  * Quit Game.

### Graphics and Visuals

* 2D backgrounds for each level with parallax scrolling effect.
* Distinct sprite assets for:
  * Player spaceship.
  * Enemy types.
  * Bosses.
  * Projectiles.
* Explosions or destruction animations for enemies and bosses.

## Design
![Diagram 1](https://github.com/user-attachments/assets/705887ce-2523-4ed2-a79e-fb50c1ea1f25)
![Diagram 2](https://github.com/user-attachments/assets/6315bbc3-2c11-49c9-80bb-29f5909e5932)
![image](https://github.com/user-attachments/assets/0b3a62e8-688a-4602-93ff-d93ce9aaa45a)

## Testing

**Player Controls**
* Test all movement directions (up, down, left, right) and ensure responsiveness.
* Test shooting projectiles and check if they behave as expected (travel direction, speed, collision).

**Health System**
* Test if the health bar decreases correctly when the player takes damage.
* Test if the player dies when health reaches zero, triggering the Game Over screen.
* Test healing (50% chance for heal).

**Enemy Behaviour**
* Test if enemies spawn correctly for all waves.
* Test different enemy types follow their defined behaviour (speed and HP).
* Test collisions between enemies and projectiles (both player and enemy projectiles).

**Boss Mechanics**
* Test if the boss spawns after all waves are completed..
* Test boss projectile shooting timing.
* Test if Level Cleared menu pops up after killing the boss.

**Collision Detection**
* Test if player projectiles destroy enemies upon collision.
* Test if enemies upon exiting the screen trigger Game Over.
* Test collisions between enemy projectiles and the player.

**Main Menu**
* Test the Main Menu and Level Selection are navigable.

###Level Cleared Screen
* Test the Level Cleared screen appears only after the boss is defeated.
* Test "Next Level" button to load the next scene.
* Test if "Back to Menu" returns to the Main Menu.

**Pause Menu**
* Test if ESC pauses the game.
* Test if "Resume Game" resumes gameplay.
* Test the functionality of "Restart Level" and "Back to Menu" buttons.

**Game Over Screen**
* Test if the Game Over screen appears when:
  * Player health reaches zero health.
  * An enemy hits the left boundary.

