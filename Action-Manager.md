Manages actions (move, rest, ability) for characters
```c# 
public static void DealDamage(int sourceCharacterId, int targetCharacterId)
```
**int sourceCharacterId** - character ID of character that is attacking

**int targetCharacterId** - character ID of character that is receiving damage

Based on attacker's base attack and defender's base defense, receiver's HP is changed.

```c# 
public static void MoveCharacter(int characterId, MapPosition destination) 
```
**int characterId** - character ID of character that is moving

**MapPosition destination** - tile that character is going to

Adjusts CharacterManager and RawMapManager accordingly to move character to destination tile.