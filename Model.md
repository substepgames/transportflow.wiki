# Model
This section describes entities that used in the game. It will give you better understanding of the subject area and game mechanics.

## Common

### Game state
Game state is a set of variables describing everything that happens. Every render frame, every sound, everything is based on game state. It is changed through services, which invoked through GUI itself.

### Tick
Tick is lowest time duration in game. [Game state](#game-state) is updated each tick. `1 tick = 1 second / 60` so each realtime second equals to 60 ticks.

### Tile map
Tile map is a set of [tiles](#tile) including its communication. Tile map is generated using [World generator](#world-generator) once the game is created and used in [Game state](#game-state).

### Tile
Tile is a smallest game entity. Describes a piece of land. Stores info about [land](#land), [roads](#road) and [buildings](#building).

Has 3 layers: ground, underground and overground. It needs to be able to store [bridges](#bridge) and [tunnels](#tunnel).


## World
Game state from the natural aspect.

### Land
Land is a state of a [tile](#tile) describing its surface natural material. It can be soil, sand, snow, rock and water. More info about surface [here](#surface).

### Biome
Biome is a set of [tiles](#tile) with the same [surface](#surface).

### Surface
Surface is a material of a [tile](#tile) itself. There are 5 types of surface, corresponding to 3 different [biomes](#biome).

Surface|Biome |Description
-------|------|-----------
Soil   |Taiga |Green color land (due to grass on soil) with [trees](#tree)
Sand   |Desert|Yellow color land (due to sand) with [tumbleweeds](#tumbleweed)
Snow   |Snowy |White color land (due to snow) with [trees](#tree)
Rock   |-     |Gray color surface (due to rock). Cannot build on them, only [tunnels](#tunnel) allowed
Water  |-     |Blue color surface (due to water). Cannot build on them, except [water ports](#water-port). Used to create [water routes](#water-route)

## Plant
Natural creations placed on tiles.

### Tree
Plant growing in [Taiga biome](#biome).

### Tumbleweed
Plant growing in [Snowy biome](#biome).

## City
[Human](#population) settlement. Cities are generated randomly using [World generator](#world-generator).

City wealth is described with its [population](#population). Each city has its own [facilities](Transport-system#facility).

### Population
Population is amount of people live in city. The one of [game units](Units#units). How population affects city's facilities [here](Transport-system#facility-level).