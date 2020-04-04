Manages the crucial ProgressQueue
```c# 
public static Queue<ProgressQueueUnit> ProgressQueue
```
Keeps track of everyone's progress in the scene

***

```c# 
public static void AddToProgressQueue(ProgressQueueUnit newCharacter)
```
**ProgressQueueUnit newCharacter** - new character to be added to the progress queue

Adds a new character to the mix of everyone in the scene, allowing it to get its own turns

```c# 
public static void CycleToNextTurn()
```
Progresses the progress queue (ex. adding speeds) until someone gets their turn (progress >= 100)

```c# 
public static void ResetCurrentCharacterProgress()
```
Resets character in front of the queue (assuming that they have completed their turn)
