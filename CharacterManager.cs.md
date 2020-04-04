Manages character stats, holds the crucial ActiveCharacters dictionary.

```c# 
public static Dictionary<int, Character> ActiveCharacters
```
Dictionary that matches a character ID (int) to a Character object (which holds the stats of a character

***

```c# 
public static void AddCharacter(Character newCharacter)
```
**Character newCharacter** - character to add to the dictionary ActiveCharacters

Adds a character to the ActiveCharacters dictionary. newCharacter's Id parameter must be a unique key in the ActiveCharacters dictionary.

```c# 
public static int AttackDefenseCurve(int level)
```
Returns curved stats based on level (base stat). Curve is polynomial and floored. (x^{1.5})

```c# 
public static void ChangeEnergy(int characterId, int change)
```
**int characterId** - character ID of character to change

**int change** - change to add to energy

Adds change to characterId's energy property

```c# 
public static void ChangeHp(int characterId, int change)
```
**int characterId** - character ID of character to change

**int change** - change to add to health

Adds change to characterId's Health property

```c# 
public static int DamageCurve(int attackLevel, int defenseLevel)
```
**int attackLevel** - attack base stat of attacker

**int defenseLevel** - attack base stat of defender

Returns damage dealt to defender, using floored damage formula (att^{2} / (att + def))

```c# 
public static int EnergyCurve(int level)
```
**int level** - energy base stat of character
Returns curved energy stat

```c# 
public static int HpCurve(int level)
```
**int level** - energy base stat of character
Returns curved energy stat