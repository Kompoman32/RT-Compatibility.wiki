# RT Group Compatibility Data
## rt_group_ammo
### RT_Ammo_fnc_grenadePickUp
**private функция**

**Описание**: Используется для бросания кастомной гранаты в виде картошки, чтобы её можно было снова поднять и пополнился боезапас картошек. (запускает также ace_advanced_throwing_fnc_pickUp)

 **Локальность**: local args, global effect

 **Environment**: Unsheduled

**Параметры**: 
 1. _helper - pickUpHelper из ace
 2. _player -  игрок, который бросает гранату
 


## rt_group_dance
###  RT_Dance_fnc_dance
**Описание**: Заставляет персонажа выполнить определённый танец. Просто обёртка для switchMove.
```sqf
sleep 0.1;
[_player, _danceAnim] remoteExec ["switchMove", 0, true];
  ```

**Локальность**: local args, global effect

**Environment**: Sheduled

**Параметры**: 
 1. _player - игрок
 2. _danceAnim -  Наименование танца (анимации)
 
###  RT_Dance_fnc_stopDance
**Описание**: Заставляет персонажа остановить танец. Просто обёртка для switchMove.
```sqf
[_player, ""] remoteExec ["switchMove", 0, true];
  ```

**Локальность**: local args, global effect

**Environment**: Unsheduled

**Параметры**: 
 1. _player - игрок
 