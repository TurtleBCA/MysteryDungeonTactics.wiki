AI Manager takes care of the behavior of non-playable characters.

```c# 
public static void CompleteTurn(int characterId)
```
**int characterId** - character ID of character that is going to be managed like a non-playable character 

Manages a non-playable character by choosing their actions (move or rest for now) and changes CharacterManager stats

```c# 
private static void Move(int characterId)
```
**int characterId** - character ID of character that is moving

Decides a place for the character to go and calls ActionManager to move the character