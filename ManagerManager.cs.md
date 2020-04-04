The main manager, managing other managers (not kidding). I guess if the other managers made up the Cabinet, this one is the President.
```c# 
public void AddCharacter(Character newCharacter)
```
**Character newCharacter** - character to add to the map

Although it has the same name as the one in CharacterManager, this one adds the character to the map, editing RawMapManager, CharacterManager, and TurnManager.

```c# 
IEnumerator ProgressAndCompleteNextTurn()
```
Runs TurnManager and waits for user to complete turn

```c# 
void Start()
```
Initializes managers