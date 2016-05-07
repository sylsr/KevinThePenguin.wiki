The Map will made up of several grids of different land types. The map config files will contain the dimensions of the map measured by how many grid pieced wide and long it is. They will also contain a 2 dimensional array of strings defining which piece of land must be placed on the map grid cell that corresponds with the array's index value. There will be a config file dedicated to the bottom layer, or the "bedrock." This layer will hold things like water that go beneath everything else. 



Next up is a config file dedicated to the ground and ice layer. It will go on top of the water and will look something like this:![Ice](https://i.imgsafe.org/4d2e944.png) (without the red lines and numbers of course). 



Make note of how the ice goes on top of the water layer. Also, the ice and all other ground types will have several shapes and corresponding file names as indicated by the numbers.



On top of that will probably be at least 2 more layers: one for rocks, plants, and other miscellaneous stuff, and one for buildings and other overhead structures. They will likely be structured in a similar way to the ice and ground layers, with multiple image modules and corresponding image file numbers.