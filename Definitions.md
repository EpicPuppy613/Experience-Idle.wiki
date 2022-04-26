## `InitMod`
`A.InitMod(id, file, dependencies)` => Returns `undefined`<br>
**THIS FUNCTION SHOULD NOT BE USED IN THE MOD DEFINITION**<br>
Loads a mod into the game
- parameter (String) id: the id of the mod<br>
- parameter (String) file: the file location of the mod<br>
- parameter (Array) dependencies: a list of mod ids that that should load before the mod
## `StartMod`
`A.StartMod(name, id, version)` => Returns `A`<br>
Start initialization of a mod<br>
Mod declaration is extremely important when it comes to save and data packaging<br>
- parameter (String) name: the display name of the mod<br>
- parameter (String) id: unique id of the mod<br>
- parameter (String) version: mod [SemVer](https://semver.org)<br>
## `EndMod`
`A.EndMod()` => Returns `A`<br>
Ends the initialization of a mod<br>
Should only be used at the very end of the mod file
## `Buyable`
`A.Buyable(name, desc, id, initial, gain, onbuy, location, condition, vars, type, tier, generate, increase, mult)` => Returns `A`
A buyable object that can be bought using a currency and produces a currency
- param (String) name: the name of the buyable
- param (String) desc: a description of the buyable
- param (String) id: unique id for the buyable
- param (Number) initial: initial price of the buyable
- param (Number) gain: price gain of the buyable
- param (Function) onbuy: execute on purchase of the buyable
- param (String) location: containing table of the buyable
- param (Function) condition: function that returns true when the buyable should be unlocked
- param (Object) vars: internal variables for the buyable
- param (String) type: purchase currency
- param (Number) tier: tier for resetting on ascension
- param (String) generate: currency to generate
- param (Function) increase: returns amount to gain, most likely going to be (rate * owned)
- param (Function) mult: returns multiplier for the buyable's generation currency
