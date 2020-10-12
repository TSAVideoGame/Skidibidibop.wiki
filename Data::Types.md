A namespace for data types which serve as an interface for sbbd data

## Type
An enum class to classify with type of data a data is.

This is used because the data types are derived from a base class, so if you want to store all your data in a single container you could
by making them all pointers to the base type, but then you would need a way to identify the data and that's where this comes in.

## Base
A pure abstract class which must have a save and load methods.

## Map
A subclass of ```Base``` for data related to the map.

### Map::Size
A struct with the tile dimensions of the map

### Map::Tile
A struct containing properties of a tile