Generates and deals with anything to do with the map (ex. tile type, who is where, etc.)
```c# 
public void GenerateMap()
```
Sets Map variable and instantiates tiles accordingly

```c# 
public void PrintMap(int mode)
```
**int mode** - what to print (0 = print tileId at a tile, 1 = print characterId at a tile)

Prints map to console for debugging

```c# 
public void ShowCharacterIds()
```
Color codes IDs in Scene view for debugging

```c# 
private void OnDrawGizmos()
```
Calls ShowCharacterIds() to make the Gizmo appear in the Scene view

```c# 
public static MapPosition FindEmptyFloorPosition() 
```
Returns a MapPosition that is empty (is a floor tile and has no characters at the tile). Useful for placing a new character or item.
