# Manual Regression Test Guide for Pixelmon Quest Plugin

## Test Cases by Task Type

### 1. Catch Pokemon Tasks

#### Basic Species Test

- Create a quest with task type "catch_pokemon" and species: "Pikachu"
- Spawn a Pikachu in the world
- Catch the Pikachu
    - **Expected**: Quest progress should increment
- Catch a different Pokemon (e.g., Rattata)
    - **Expected**: Quest progress should not increment

#### Not Species Test

- Create a quest with task type "catch_pokemon" and not_species: "Rattata", "Pidgey"
- Catch a Pikachu
    - **Expected**: Quest progress should increment
- Catch a Rattata
    - **Expected**: Quest progress should not increment

#### Pokeball Type Test

- Create a quest with:
    - type: "catch_pokemon"
    - poke_balls: "ultra_ball", "master_ball"
- Catch a Pokemon with an Ultra Ball
    - **Expected**: Quest progress should increment
- Catch a Pokemon with a regular Pokeball
    - **Expected**: Quest progress should not increment
- Catch a Pokemon with a Master Ball
    - **Expected**: Quest progress should increment

#### Pokemon Types Test

- Create a quest with task type "catch_pokemon" and pokemon_types: "Electric"
- Catch any Electric-type Pokemon (e.g., Pikachu, Voltorb)
    - **Expected**: Quest progress should increment
- Catch a non-Electric Pokemon
    - **Expected**: Quest progress should not increment

#### Palette Test

- Create a quest with task type "catch_pokemon" and palettes: "shiny"
- Spawn and catch a shiny Pokemon
    - **Expected**: Quest progress should increment
- Catch a normal Pokemon
    - **Expected**: Quest progress should not increment

#### Legendary Only Test

- Create a quest with task type "catch_pokemon" and legendary_only: true
- Spawn and catch a legendary Pokemon (e.g., Mewtwo)
    - **Expected**: Quest progress should increment
- Catch a non-legendary Pokemon
    - **Expected**: Quest progress should not increment

#### Pokemon Level Test

- Create a quest with task type "catch_pokemon" and pokemon_level: 30
- Catch a Pokemon level 30 or higher
    - **Expected**: Quest progress should increment
- Catch a Pokemon below level 30
    - **Expected**: Quest progress should not increment

### 2. Clean Fossils Tasks

#### Basic Functionality

- Create a quest with task type "clean_fossils"
- Obtain any fossil item
- Use the fossil cleaner machine
    - **Expected**: Quest progress should increment

#### Specific Fossil Test

- Create a quest with:
    - type: "clean_fossils"
    - fossils: "helix", "dome"
- Clean a Helix Fossil
    - **Expected**: Quest progress should increment
- Clean a Dome Fossil
    - **Expected**: Quest progress should increment
- Clean an Old Amber
    - **Expected**: Quest progress should not increment

### 3. Defeat Pokemon Tasks

#### Basic Combat Test

- Create a quest with task type "defeat_pokemon"
- Defeat any Pokemon in battle
    - **Expected**: Quest progress should increment

#### Wild Only Test

- Create a quest with:
    - type: "defeat_pokemon"
    - wild_only: true
- Defeat a wild Pokemon
    - **Expected**: Quest progress should increment
- Defeat a trainer's Pokemon (NPC or player)
    - **Expected**: Quest progress should not increment

#### PvP Only Test

- Create a quest with:
    - type: "defeat_pokemon"
    - pvp_only: true
- Defeat another player's Pokemon
    - **Expected**: Quest progress should increment
- Defeat a wild Pokemon or NPC trainer's Pokemon
    - **Expected**: Quest progress should not increment

#### Species and Level Test

- Create a quest with:
    - type: "defeat_pokemon"
    - species: "Gyarados"
    - pokemon_level: 40
- Defeat a level 40+ Gyarados
    - **Expected**: Quest progress should increment
- Defeat a lower level Gyarados
    - **Expected**: Quest progress should not increment
- Defeat a level 40+ different Pokemon
    - **Expected**: Quest progress should not increment

### 4. Evolve Pokemon Tasks

#### Evolution Types Test

#### Basic Evolution Test

*  Create a quest with type "evolve_pokemon"
*  Obtain a Pokemon that can evolve (e.g., Charmander)
*  Level it up until evolution
	*  **Expected**: Quest progress should increment

#### Species-Specific Evolution

* Create a quest with:
    - type: "evolve_pokemon"
    - species: "Charmeleon"
* Evolve a Charmeleon into Charizard
	* **Expected**: Quest progress should increment
* Evolve a different Pokemon
	* **Expected**: Quest progress should not increment

#### Level-Based Evolution Test

* Create a quest with:
    - type: "evolve_pokemon"
    - evolution_types: "leveling"
* Evolve a Pokemon that evolves by leveling (e.g., Charmander → Charmeleon)
	* **Expected**: Quest progress should increment
* Try evolving a Pokemon using an evolution stone
	* **Expected**: Quest progress should not increment

#### Item Interaction Evolution Test

* Create a quest with:
    - type: "evolve_pokemon"
    - evolution_types: "interact"
* Evolve a Pokemon using an evolution stone (e.g., Pikachu → Raichu with Thunder Stone)
	* **Expected**: Quest progress should increment
* Evolve a Pokemon through leveling
	* **Expected**: Quest progress should not increment

#### Trading Evolution Test

* Create a quest with:
    - type: "evolve_pokemon"
    - evolution_types: "trade"
* Evolve a Pokemon through trading (e.g., Haunter → Gengar)
	* **Expected**: Quest progress should increment
* Evolve a Pokemon through other methods
	* **Expected**: Quest progress should not increment

### 5. Fish Pokemon Tasks

#### Basic Fishing Test

* Create a quest with task type "fish_pokemon"
* Use a fishing rod to catch any Pokemon
	* **Expected**: Quest progress should increment

#### Rod Type Test

- Create a quest with:
    - type: "fish_pokemon"
    - rods: "goodrod", "superrod"
- Fish using each specified rod type
    - **Expected**: Quest progress should increment
- Fish using an unspecified rod (e.g., Old Rod)
    - **Expected**: Quest progress should not increment

### 6. Use Moves Tasks

#### Basic Move Usage

* Create a quest with task type "use_moves"
* Enter a battle
* Use any move
	* **Expected**: Quest progress should increment

#### Specific Moves Test

- Create a quest with:
    - type: "use_moves"
    - moves: "thunderbolt", "thunder_wave"
- Use specified moves in battle
    - **Expected**: Quest progress should increment for each use
- Use other moves
    - **Expected**: Quest progress should not increment

### 7. Hatch Pokemon Eggs Tasks

#### Basic Hatching Test

* Create a quest with task type "hatch_egg"
* Obtain a Pokemon egg
* Hatch the egg
	* **Expected**: Quest progress should increment

#### Species-Specific Hatching

* Create a quest with:
    - type: "hatch_egg"
    - species: "Togepi"
* Obtain and hatch a Togepi egg
	* **Expected**: Quest progress should increment
* Hatch a different Pokemon egg
	* **Expected**: Quest progress should not increment