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
  * Enemy 1: Moderate speed, Moderate health.
  * Enemy 2: Slower speed, High Health.
  * Enemy 3: Fastest speed, Low health.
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
![image](https://github.com/user-attachments/assets/28839e8e-6c56-43f8-b55e-59c6343ac47e)
All movement works
* Test shooting projectiles and check if they behave as expected (travel direction, speed, collision).
![image](https://github.com/user-attachments/assets/34890f17-1396-48ab-8b62-1a8ec88fcc70)
Shooting projectiles behave as expected.

**Health System**
* Test if the health bar decreases correctly when the player takes damage.
![image](https://github.com/user-attachments/assets/fee8cb99-6a75-4fd2-baa2-5838f669f7f2)
The health bar decreases correctly when the player takes damage.
* Test if the player dies when health reaches zero, triggering the Game Over screen.
![image](https://github.com/user-attachments/assets/db128273-3ded-4a08-9a09-0a1b2e7ec476)
Player dies when health reaches zero, triggering the Game Over screen.
* Test healing (50% chance for heal).
![image](https://github.com/user-attachments/assets/aaf0ccf2-1a79-4e68-84d6-96db3545e8c7)
Healing works

**Enemy Behaviour**
* Test if enemies spawn correctly for all waves.
![image](https://github.com/user-attachments/assets/283146fa-4400-4d58-8ed4-1ef5872c09b0)
![image](https://github.com/user-attachments/assets/a3ba5a17-37ea-47f6-a696-8dd674a49069)
![image](https://github.com/user-attachments/assets/d23310b8-184d-4a7c-8085-18b8f551774e)
Enemies spawn correctly for all waves.

**Boss Mechanics**
* Test if the boss spawns after all waves are completed.
![image](https://github.com/user-attachments/assets/2aab5b0e-aa82-4f63-ae37-3bb4a754d14f)
Boss spawns after all waves are completed.
* Test boss projectile shooting timing.
![image](https://github.com/user-attachments/assets/f366cfa9-dff9-4733-9d5d-64a8bac133e2)
Correct boss projectile shooting timing.
* Test if Level Cleared menu pops up after killing the boss.
![image](https://github.com/user-attachments/assets/24ea9bd7-9ffa-4b34-aa5a-cb4ada91df9a)
Level Cleared menu pops up after killing the boss.

**Collision Detection**
* Test if player projectiles destroy enemies upon collision.
![image](https://github.com/user-attachments/assets/0d7d6f68-e8f9-4c2a-babf-e3233e238b3e)
Player projectiles destroy enemies upon collision.
* Test if enemies upon exiting the screen trigger Game Over.
![image](https://github.com/user-attachments/assets/14bf9f10-3d32-41ae-8d51-9a06f48e3502)
Enemies upon exiting the screen trigger Game Over.
* Test collisions between enemy projectiles and the player.
![image](https://github.com/user-attachments/assets/6734578e-a52e-4716-8cb0-74be915c7c40)
Collisions between enemy projectiles and the player work.

**Main Menu**
* Test the Main Menu and Level Selection are navigable.
![image](https://github.com/user-attachments/assets/407042f4-e63a-43df-8376-e8f82c657ad8)
![image](https://github.com/user-attachments/assets/d29981b4-c4c9-4025-b28e-f66d5f58cbb2)
Main Menu and Level Selection are navigable.

###Level Cleared Screen
* Test the Level Cleared screen appears only after the boss is defeated.
![image](https://github.com/user-attachments/assets/b6a08ce3-1c69-4f0c-ba09-4537878f6975)
Level Cleared screen appears only after the boss is defeated.
* Test "Next Level" button to load the next scene.
![image](https://github.com/user-attachments/assets/32e18f9b-512c-4d06-9683-794b47980c52)
"Next Level" button to load the next scene.
* Test if "Back to Menu" returns to the Main Menu.
![image](https://github.com/user-attachments/assets/5bed8b01-736f-4fac-a4bd-0911b8379d38)
"Back to Menu" returns to the Main Menu.

**Pause Menu**
* Test if ESC pauses the game.
![image](https://github.com/user-attachments/assets/7ef57db7-e60d-4e4b-a7d8-43e74adf2647)
ESC pauses the game.
* Test if "Continue" resumes gameplay.
![image](https://github.com/user-attachments/assets/b8722313-ef99-4ca4-9c0d-150f50f5f963)
"Continue" resumes gameplay.
* Test the functionality of "Restart Level" and "Back to Menu" buttons.
![image](https://github.com/user-attachments/assets/b2e984ed-256f-418f-a329-982f4637cab0)
![image](https://github.com/user-attachments/assets/e04b1b44-4ef1-4bb8-9484-c33800ac64ae)
"Restart Level" and "Back to Menu" buttons work

**Game Over Screen**
* Test if the Game Over screen appears when:
  * Player health reaches zero health.
   ![image](https://github.com/user-attachments/assets/0044a358-aa55-4d27-b704-e67a40f790c6)
   Game Over screen appears when player health reaches zero health.
  * An enemy hits the left boundary.
   ![image](https://github.com/user-attachments/assets/ac942206-288a-41b1-89e5-909d2dda3e63)
   Game Over screen appears when an enemy hits the left boundary

## Evaluation
* The core gameplay mechanics of Warden of the Cosmos are largely implemented and functional. The player can move the spaceship smoothly in all directions, and shooting mechanics are responsive with a cooldown system to prevent spamming. The health system is operational, displaying hearts that update dynamically when the player takes damage or heals. However, while damage and healing work as intended, some earlier issues with UI updates required debugging. Death now triggers the Game Over screen correctly. Enemy behaviour is complete, with waves spawning and behaving as intended. Boss mechanics, including spawning at the end of the level, movement, and shooting, are functional.
* The UI and navigation systems are polished and intuitive. The Main Menu allows smooth transitions to level selection or quitting the game. Level selection properly and handles transitions seamlessly. The Pause Menu is fully functional, pausing the game and allowing the player to resume, restart, or quit. The Game Over and Level Cleared screens behave as expected, appearing only under the correct conditions. The Level Cleared screen adapts to hide the Next Level button when on the final level. Button interactions across all menus work correctly, contributing to a user-friendly interface.
* Visually, the game features appealing background scrolling to simulate movement, with smooth stopping points at the end of each level. Enemy and boss animations, particularly death animations, provide satisfying feedback when defeating foes. The UI design is cohesive, with consistent placement of health bar, menus, and buttons. However, there is room to further polish transitions between certain animations to enhance overall smoothness.
