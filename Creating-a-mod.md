Creating a mod requires fundamental knowledge of JavaScript. If you already know another programming language, JavaScript shouldn't be too hard to pick up.

### 1. Find someplace to host your mod file
The easiest way to do this is to use a GitHub repository, although other file sharing services also work
### 2. Set up your development environment
Although you can create the entire mod without referencing `objects.js`, it is not recommended.<br>
The recommended IDE for creating a mod is Visual Studio Code, although other IDEs will work.
### 3. Reference `objects.js` in your workspace
There are several ways to accomplish this, the easiest method is to externally reference [`objects.js`](https://raw.githubusercontent.com/EpicPuppy613/Experience-Idle/main/objects.js) in your workspace.<br>
For VSCode, you can create a jsconfig.json file and include the raw `objects.js` url.
### 4. Create your mod file
You can name this anything you want but make sure it ends in `.js`.
### 5. Define your mod in the game
You will new two functions for this. First, start your mod file with `A`.<br>
`A` is the modding api object registered in the game. Any functions that use A will be able to be chained together.<br>
After `A`, you first need to start the mod initialization. You can do this with [`.StartMod(name, id, version)`](definitions#startmod). <br>
`name` should be the display name of your mod. This should be in string format. This will be displayed in the ingame mod menu (wip). <br>
`id` should be a unique id identifier for the mod. This should be in string format. Try to make the id long enough so that other mods won't conflict with it. The id of the base game data is `base`<br>
`version` should be the [semver](https://semver.org) of the mod. This should be in string format. The version is only displayed in the mod menu. <br><br>
After calling the [`StartMod`](definitions#startmod) function, after the closing bracket, there should be a [`CloseMod`](definitions#closemod) function. <br>
The [`.CloseMod();`](definitions#closemod) function should be at the very end of your mod file. Calling the function will cause the game to finish initializing your mod and begin the save loading process. <br>
Additionally, the semicolon will end the chain of functions that define your mod.
### Formatting
The mod file can be formatted with any amount of whitespace or newlines in and in between the definitions. This can allow for better organization of your mod. <br>
As an example, reference [`data.js`](https://github.com/EpicPuppy613/Experience-Idle/blob/main/data.js).