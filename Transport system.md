# Transport system

## Transport types
There are 4 types of transport: [Roadway](#roadway), [Railway](#railway), [Airway](#airway), [Waterway](#waterway).

Each of them correspond to some [vehicle type](#vehicle-types).

Transport type        |Vehicle type
----------------------|------------
[Roadway](#roadway)   |[Car](#car)
[Railway](#railway)   |[Train](#train)
[Airway](#airway)     |[Plane](#plane)
[Waterway](#waterway) |[Ship](#ship)

### Roadway

### Railway

### Airway

### Waterway

## Vehicle types
There are 4 types of vehicles: [Car](#car), [Train](#train), [Plane](#plane), [Ship](#ship).

Each of them correspond to some [transport type](#transport-types).

Transport type       |Vehicle type
---------------------|------------
[Roadway](#roadway)  |[Car](#car)
[Railway](#railway)  |[Train](#train)
[Airway](#airway)    |[Plane](#plane)
[Waterway](#waterway)|[Ship](#ship)

### Car

### Train

### Plane

### Ship

## Depot

## Routes

## Cargo

### Cargo list

### Cargo tree

## Facility
Facility is a waypoint of transportation route. All you do is transporting [cargos](#cargo) from one facility to another to make money. Each city has it's own facilities. There are 3 types.

Type            |Functionality
----------------|-------------
Supplier        |Create cargo, not require raw material
Manufacturer    |Create cargo, require other cargo as raw material. Manufacturing schemas [here](#cargo-tree)
Consumer        |Not create cargo, require other cargo to consume

### Facility list

### Facility level
Each facility has its own level that describes how big it is. The higher level it has - more cargos it's produce/consume. If facility is placed in [city](Model#city), then its level fully depends on [city population](Model#population). Dependency of facility level on population is shown in table.

Facility level           |City population
-------------------------|---------------
1                        |[0, 100]
2                        |[101, 200]
3                        |[201, 500]
4                        |[501, 1k]
5                        |[1k, 2k]
6                        |[2k, 5k]
7                        |[5k, 10k]
8                        |[10k, 20k]
9                        |[20k, 50k]
10                       |[50k, ∞]