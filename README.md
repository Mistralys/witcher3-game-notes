# The Witcher 3 Game Notes

Game notes for playing and modding the Witcher 3.

## Modding with Vortex

### Merging Scripts

Don't use Vortex' auto-installed script merger, but this instead: 

### Missing Merged Scripts Mod

1. Open the game's documents folder: `C:\Users\{USERNAME}\Documents\The Witcher 3`
2. Open `mods.settings`
3. Add the entry below at the very top:

```
[mod0000_MergedFiles]
Enabled=1
Priority=0
```

> NOTE: Relaunch Vortex to see the mod000_MegedFiles mod in the load order screen.

## Enabling the Console

1. Open the game install folder
2. Navigate to `bin/config/base`
3. Open `general.ini`
4. Add the line `DBGConsoleOn=true`

Open the console with the `~` tilde key.

