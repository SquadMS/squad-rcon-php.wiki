## Attention
**1.0.0  is a major/breaking version (https://semver.org/)**.  

Make sure to check out the new method names and changes regarding the `serverPopulation()` method in the Readme and the following links:  
* https://github.com/Deutsche-Squad-Gemeinschaft/squad-rcon-php#get-current-server-population-teams-squads-players  
* https://github.com/Deutsche-Squad-Gemeinschaft/squad-rcon-php/blob/master/src/Data/Population.php  

## Update
In order to update to it set the version constraint to `^1.0.0` in your composer.json:
```json
{
  "dsg/squad-rcon-php": "^1.0.0",
}
```
and run `composer update` in a temrinal from your project root.

## Quick Upgrade-Guide:
- `serverPopulation()` now returns an instance of `Population`, replace your usage of it's result with `$population->getTeams()`
- Replace `currentPlayers()` with `listPlayers()`
- Replace `kick()` with `adminKick()`
- Replace `kickById()` with `adminKickById()`
- Replace `ban()` with `adminBan()`
- Replace `banById()` with `adminBanById()`
- Replace `restartMatch()` with `adminRestartMatch()`
- Replace `endMatch()` with `adminEndMatch()`
- Replace `setSlots()` with `adminSetMaxNumPlayers()`
- Replace `setPassword()` with `adminSetServerPassword()`