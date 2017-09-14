### Welcome to the wiki!
This is the guide how to use the api in a demo.

Here is a step by step example:
1. download the file [here](https://github.com/Jummit/rpg-game)
2. edit the 'demo' file and clear it. this is the file which will be executed.
3. insert this: `os.loadAPI("/rpgGame/api")` This will load the api which can now be used
4. add a new place. Use the [newPlace()](https://github.com/Jummit/rpg-game/wiki/new-place) function to create a place. You dont have to fill all arguments yet, you can do that later. Now it should look like this:

```lua
os.loadAPI("(/rpgGame/api")

local place = api.newPlace()
```

5. the place now needs an image, npcs, portals, items and more. All things are in the wiki.