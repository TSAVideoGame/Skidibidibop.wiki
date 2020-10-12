[Code](https://github.com/TSAVideoGame/Skidibidibop/blob/master/game/src/core/core_manager_manager.h)

Manages all of the object managers.

This will be optimized to have an active objects ```deque``` which will only update/draw managers if they are involved in the current game state.