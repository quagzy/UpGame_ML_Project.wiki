List of headers and what does what:
* Columns : Total number of columns
* Image : Holds the path to where the linked image is stored
* Image Height / Width : Dimensions of the image in pixels
* Margin : I have no clue
* Name : Name of the JSON file
* Spacing : I have no clue

***

* Terrains : Has a list of all the terrains marked in the map
* * Name : Name of the terrain
* * Properties : Default Value of the terrain
* * Property Types : Data type of the value
* * Tile : Number of tiles marked with the terrain

***

* Tile Count : Total number of tagged tiles
* Tile Height : Height of a tile in pixels

***

* Tile Properties : List of all tiles
* * <Tile Name> : ID of the tile, and what type of tile it is (for this project there are only 'rough' tiles, and only tagged tiles are logged)

* Tile Property Types: List of all tiles
* * <Tile Name> : ID of the tile, and the data types it stores (for this project all tiles hold boolean values, and since only tagged tiles are shown, all will have true in the properties section)


***

***


## (The Important Area)

* Tiles : List of all tiles
* * <Tile Name> : ID of the tile
* * * Terrain : Integer values representing the terrain type in the tile. The values are in an array of four number, each number corresponding to 1/4th of the tile. The positive integer specifies which terrain type it is, according to the order of the listed terrain types (if the terrains are a,b,c ; then 0 means no terrain, 1 means a, 2 means b, and 3 means c).
If the tile is not marked within the rough, instead of 0 the no-terrain area is marked with -1.

***

***
* Tile Width : Width of a tile in pixels
* Type : Type of file (map or tileset)