
# Функции
## Примечание 
Unsheduled* и Sheduled* - означает, что функция сама вызовет в нужном Environment.
т.е. если стоит Sheduled*, а функцию вызвали через call, то функция сама вызовет себя через spawn, а если вызвали через spawn, то никаких дополнительных spawn не вызовется и возвращённый Script Handle будет указывать на этот вызов.

## rt_group_dance
###  RT_Dance_fnc_dance
**Описание**: Заставляет персонажа выполнить определённый танец. Просто обёртка для switchMove.
```sqf
sleep 0.1;
[_player, _danceAnim] remoteExec ["switchMove", 0, true];
  ```

**Локальность**: local args, global effect

**Environment**: Sheduled*

**Параметры**: 
 1. _player - игрок
 2. _danceAnim -  Наименование танца (анимации)

**Примеры**: 

```sqf
[player, "kka3_russiandance"] call RT_Dance_fnc_dance
```
 
###  RT_Dance_fnc_stopDance
**Описание**: Заставляет персонажа остановить танец. Просто обёртка для switchMove.
```sqf
[_player, ""] remoteExec ["switchMove", 0, true];
  ```

**Локальность**: local args, global effect

**Environment**: Unsheduled

**Параметры**: 
 1. _player - игрок

**Примеры**: 

```sqf
[player] call RT_Dance_fnc_stopDance
```
 
 ### RT_Dance_fnc_isDancing
**Описание**: Проверяет играет ли сейчас какая-то анимация танца (проверяет по доступным танцам).

**Локальность**: local args

**Environment**: Unsheduled

**Параметры**: 
 1. _player - игрок


**Примеры**: 

```sqf
[player] call RT_Dance_fnc_isDancing; // returns True
```


## rt_group_dialog
###  RT_DialogSystem_fnc_OpenDialog
**Описание**: Открывает диалоговую систему, заданную специальным типо данных.

**Локальность**: local args

**Environment**: Sheduled

**Параметры**: 
 1. _target - Персонаж с которым открывается диалог (напр. Торговец)
 2. _dialogOptions - Массив со всеми возможными строчками диалога, имещуюие тип DialogItem (см. Типы данных)

**Типы данных**: 

```sqf
DialogItem (HashMap):
	id: <HashMapKey> -  ключ этого item'а, для последующей идентификации
	text: <string || TEXT> - текст, который говорит Speaker (можно использовать Structured Text)
	sound: <string> - название файла звука речи Speaker из CfgSounds
	textTime: <Number> - Длительность отображаемого текста (в основном должна соответствовать длине звукового файла)
	next: <HashMapKey || CODE> - ключ следующей строчки, которую надо будет отобразить после этой, (если есть options, То не учитывается)
		Если CODE,то он должен возвращать этот ключ. 
		Аргументы передающиеся внутрь:
			0: _speaker - соответвует Speaker
			1: _hash - переданный список всех DialogItem, запакованный в createHashMap, по id
			2: _stage - этот DialogItem
	nextSilent: <Boolean> - Выключает звук на следующей строчке (и пропускает строчку, если нет options).
	callbackBefore: <CODE> - код выполняющийся перед произношением фразы (после установки текста в Control с текстом Speaker'а)
		Аргументы передающиеся внутрь:
			0: _speaker - соответвует Speaker
			1: _hash - переданный список всех DialogItem, запакованный в createHashMap, по id
			2: _stage - этот DialogItem
	callbackAfter: <CODE> - код выполняющийся после произношения фразы (после установки текста в Control с текстом Speaker'а и во все Control'ы с Опциями диалога)
		Аргументы передающиеся внутрь:
			0: _speaker - соответвует Speaker
			1: _hash - переданный список всех DialogItem, запакованный в createHashMap, по id
			2: _stage - этот DialogItem
	options: <ARRAY<DialogItemOption>> - Опции, если нужно сделать диалог и требуется ответ пользователя

DialogItemOption (HashMap):
	text: <string> - текст который отображается в кнопке.
	condition: <CODE> - Код с условием показа кнопки, если true, то кнопка отображается,иначе нет
	conditionDisabled: <CODE>  - Код с условием блокировки кнопки, если возвращается true, то кнопка заблокирована
	textDisabled: <string> - текст который отображается в кнопке, если conditionDisabled возвращает true (если не задано, то берё1тся text)
	next: <Number || CODE> - ключ следующей строчки, которую надо будет отобразить после этой.
		Если CODE,то он должен возвращать этот ключ. 
		Аргументы передающиеся внутрь:
			0: _speaker - соответвует Speaker
			1: _hash - переданный список всех DialogItem, запакованный в createHashMap, по id
			2: _stage - этот DialogItem
			3: _option - этот DialogItemOption
	callback: <CODE> - код выполняющийся при нажатии на кнопку (До перехода к следующему пункту)
		Аргументы передающиеся внутрь:
			0: _speaker - соответвует Speaker
			1: _hash - переданный список всех DialogItem, запакованный в createHashMap, по id
			2: _stage - этот DialogItem
			3: _option - этот DialogItemOption
```

**Примеры**: 



```sqf
_arguments = [
	createHashMapFromArray [
		["id", 0], 
		["text", parseText "<t size='5' color='#ff0000'>Привет<t><br/><t size='2' color='#ffffff'>хочешь купить что-нибудь?</t>"],
		["sound", "shopOwnerHello"],
		// ["soundArgs", [100, 1, 2, 0]],
		["textTime", 1.66],
		["callbackBefore", {systemChat "Приветственная фраза началась"}],
		["callbackAfter", {systemChat "Приветственная фраза закончилась"}],
		["options", [
			createHashMapFromArray [
				["text", "Да, хочу Хлеб"],
				["next", 1],
				["callback", {systemChat "Нажали на Хлеб"}]
			],
			createHashMapFromArray [
				["text", "Да, хочу Сыр"],
				["condition", {NeedCheese}],
				["conditionDisabled", {
					params ["_speaker", "_hash", "_stage", "_option"];

					_speaker getVariable ["cheeseCount", 2] <= 0
				}],
				["textDisabled", "Да, хочу Сыр (Сыр закончился)"],
				["next", {
					params ["_speaker", "_hash", "_stage", "_option"];

					if (_speaker getVariable ["cheeseCount", 2] != 2) exitWith { 21};

					2 
				}],
				["callback", {}]
			],
			createHashMapFromArray [
				["text", "Да, хочу Колбасу"],
				["next", 3], 
				["callback", {systemChat "Нажали на Колбасу"}]
			],
			createHashMapFromArray [
				["text", "Пока"],
				["next", -1],
				["callback", {systemChat "Нажали на Пока"}]
			],
			createHashMapFromArray [
				["text", "Пока"],
				["next", -1],
				["callback", {systemChat "Нажали на Пока"}]
			],
			createHashMapFromArray [
				["text", "Пока"],
				["next", -1],
				["callback", {systemChat "Нажали на Пока"}]
			],
			createHashMapFromArray [
				["text", "Пока"],
				["next", -1],
				["callback", {systemChat "Нажали на Пока"}]
			],
			createHashMapFromArray [
				["text", "Пока"],
				["next", -1],
				["callback", {systemChat "Нажали на Пока"}]
			]
		]]
	],
	createHashMapFromArray [
		["id", 1],
		["text", "Вот тебе хлеб, свеженкий, только из печки"],
		["sound", "shopOwnerBread"],
		["textTime", 2.5],
		["next", 0],
		["nextSilent", true],
		["callbackBefore", {systemChat "Фраза про Хлеб началась"}],
		["callbackAfter", {systemChat "Фраза про Хлеб закончилась"}]
	],
	createHashMapFromArray [
		["id", 2],
		["text", "Вот тебе сыр... козий, как ты любишь. Из самого Ореокастро!"],
		["sound", "shopOwnerCheese"],
		["textTime", 4.2],
		["next", 0],
		["callbackBefore", {systemChat "Фраза про Сыр началась"}],
		["callbackAfter", {
			systemChat "Фраза про Сыр закончилась";
		
			params ["_speaker", "_hash", "_stage"];
			_cheeseCountLeft = (_speaker getVariable ["cheeseCount", 2]) - 1;
			systemChat format ["Вам выдали Сыр. Осталось %1", _cheeseCountLeft];

			_speaker setVariable ["cheeseCount", _cheeseCountLeft];
		}]
	],
	createHashMapFromArray [
		["id", 21],
		["text", "Ты же уже купил Сыр. Тебе второй нужен? Ну ладно, держи."],
		["sound", "shopOwnerCheese2"],
		["textTime", 4.3],
		["next", 0],
		["callbackBefore", {systemChat "Фраза про Сыр 2 началась"}],
		["callbackAfter", {
			systemChat "Фраза про Сыр 2 закончилась";
		
			params ["_speaker", "_hash", "_stage"];
			_cheeseCountLeft = (_speaker getVariable ["cheeseCount", 2]) - 1;
			systemChat format ["Вам выдали Сыр. Осталось %1", _cheeseCountLeft];

			_speaker setVariable ["cheeseCount", _cheeseCountLeft];
		}]
	],
	createHashMapFromArray [
		["id", 3],
		["text", "Держи колбасу, докторскую, сегодня она ничё такая!"],
		["sound", "shopOwnerSausage"],
		["textTime", 4.1],
		["next", 0],
		["callbackBefore", {systemChat "Фраза про Колбасу началась"}],
		["callbackAfter", {systemChat "Фраза про Колбасу закончилась"}]
	]
];

[_target, _dialogOptions] spawn RT_DialogSystem_fnc_OpenDialog;
```
## rt_group_items
###  RT_Items_fnc_createItemStah
**Описание**: Создаёт в точке и в выбранном направлении (или если передать объект, то в его позиции и направлении) groundweaponholder с описанными предметами.

**Локальность**: global args, global effect

**Environment**: Sheduled* (на сервере)

**Параметры**: 
 1. _posOrObj - Позиция и направление ( [x, y, z, _direction] ) или Объект, позицию и направление которого надо использовать
 2. _items - Список предметов типа ItemDesc  (см. Типы данных).

**Типы данных**: 

```sqf
ItemDesc - массив [_name, _count, _isBackpack]:
	1. _name - тип предмета (Class) (напр. "30Rnd_65x39_caseless_mag")
	2. _count - количество предметов этого типа
	3. _isBackpack - используется если надо добавить Рюкзаки (default: false)
```

**Примеры**: 

```sqf
  [_posOrObj,
      [
          ["30Rnd_65x39_caseless_mag", 5],
          ["Item_U_Rangemaster", 1],
          ["B_Carryall_ocamo", 2, true]
      ]
  ] call RT_Items_fnc_createItemStash;
```

###  RT_Items_fnc_createResupply
**Описание**: Создаёт в ящике указанное количество боеприпасов для всех орудий (если есть) **каждого** игрока.

**Локальность**: global args, global effect

**Environment**: Sheduled* (на сервере)

**Параметры**: 
 1. _ammoBox - Ящик, куда добавлять патроны.
 2. _numPrim - Количество боеприпасов Основного оружия. (default: 10)
 3. _numHand - Количество боеприпасов оружия в пистолетном слоте. (default: 2)
 4. _numSec - Количество боеприпасов оружия в Launcher слоте. (default: 2)
 5. _numUndBar - Количество боеприпасов подствольника Основного оружия. (default: 2)

**Примеры**: 

```sqf
Если на сервере 3 игрока:
	[_ammoBox, 5, 3, 1, 1] call RT_Items_fnc_createResupply; 
	/*
		5 для Основого оружия 1го игрока + 5 для Основого оружия 2го игрока + 5 для Основого оружия 3го игрока.
		3 для Пистолета 1го игрока + 3 для Пистолета 2го игрока + 3 для Пистолета 3го игрока.
		1 для Лаунчера 1го игрока + 1 для Лаунчера 2го игрока + 1 для Лаунчера 3го игрока.
		1 для Подствольника 1го игрока (если есть) + 1 для Подствольника 2го игрока (если есть) + 1 для Подствольника 2го игрока (если есть).
	*/

  [_ammoBox, 2, 0, 0, 0] call RT_Items_fnc_createResupply; // Только 3 магазина для Основного оружия (для каждого игрока)
```

## rt_group_music
###  RT_Music_fnc_setupMusic
**Описание**:  Включает плейлист с музыкой с определённым типо музыки (активная, спокойная).

**Локальность**: global effect

**Environment**: Unsheduled

**Параметры**: 
 1. _musicKind - тип музыки ("pause", "calm", "action"). (default: "pause")
 2. _fadeTime - сколько секунд дать для затухания музыки. (default: 5)

**Примеры**: 
```sqf
["action", 6] call RT_Music_fnc_setupMusic; // Музыка переключиться через 6 секунд затухания + 6 секунд нарастания.

[] call RT_Music_fnc_setupMusic; // Музыка остановится.
```

## rt_group_spectator
###  RT_Spectator_fnc_initServer
**Описание**:  Настраивает хэндлеры для режима Наблюдателя на Сервере.

**Локальность**: global effect

**Environment**: Sheduled* (на сервере)

**Параметры**: 
<Отсутствуют>

**Примеры**: 
```sqf
[] call RT_Spectator_fnc_initServer;
```

## rt_group_support
###  RT_Support_fnc_expressArtillery
**Описание**:  Через некоторое время создаёт удар артиллерии на месте предмета. **После этого удаляет этот предмет**. (используется для броска красного дыма)

**Локальность**: local arguments, global effect

**Environment**: Sheduled*

**Параметры**: 
1. _projectile -  предмет для отслеживания позиции.
2. _params - параметры задержки удара артилерии и параметры самого удара. (ArtParams, см. Типы данных)

**Типы данных**: 
```sqf
ArtParams:
	1. _sleepTime - Время задержки удара. (default: 10)
	(...params from BIS_fnc_fireSupportVirtual)
	2. _ammo = ammo. (default: "Sh_82mm_AMOS")
	3. _radius = radius. (default: 50)
	4. _rounds = rounds. (default: 12)
	5. _roundsDelay = delay. (default: 0.25)
	6. _conditionEnd = conditionEnd. (default: {false})
	7. _safezoneRadius = safezone. (default: 0)
	8. _altitude = alt. (default: 100)
	9. _roundSpeed = speed. (default: 150)
	10. _sounds = sounds. (default: [""])
```

**Примеры**: 
```sqf
[_projectile] call RT_Units_fnc_expressArtillery;

[_projectile, [5, "Sh_82mm_AMOS", 300, 20, 0.5, {false}, 100, 100, 200, [""]] ] call RT_Units_fnc_expressArtillery;
```

###  RT_Support_fnc_fireSupportVirtualSquare
**Описание**:  Как стрельба BIS_fnc_fireSupportVirtual, но позволяет задать прямоугольные зоны обстрела и safe-зоны.

**Локальность**: global arguments, global effect

**Environment**: Sheduled

**Параметры**: 
1. _virtualSupportParams -  настройки из BIS_fnc_fireSupportVirtual (см его параметры).
2. _bombArea - Зона обстрела BombAreaParams. (см. Типы данных)
3. _safeArea - Зона куда не будет вестись обстрел BombAreaParams. (см. Типы данных)

**Типы данных**: 
```sqf
BombAreaParams:
	Задаётся 4мя или 5ю параметрами схожими с тем, что возвращает функция BIS_fnc_getArea. [_center, _a, _b, _angle, _isRectangle]:
	1. _center - центр квадрата обстрела
	2. _a - радиус от центра по горизонтальной оси (см setTriggerArea).
	3. _b - радиус от центра по перпендикулярной оси (см setTriggerArea).
	4. _angle - угол поворота зоны вокруг Z оси, относительно положительного направления оси Y.
	5. _isRectangle -  является ли зона прямоугольником. (default: true)
```

**Примеры**: 
```sqf
[[BIS_Player,nil,100,24,10], (_trigger call BIS_fnc_getArea) select [0, 5]] spawn RT_Support_fnc_fireSupportVirtualSquare;

[[BIS_Player,"Sh_82mm_AMOS",100,24,10], [[0,0,0], 10,10, 0], [0,0,0], 0,0, 0]] spawn RT_Support_fnc_fireSupportVirtualSquare;

[[[3600,3600,0],"Sh_82mm_AMOS",100,24,10], [[0,0,0], 10,10, 0, false], [0,0,0], 0,0, 0]] spawn RT_Support_fnc_fireSupportVirtualSquare;
```


## rt_group_units
###  RT_Units_fnc_enemyWaves
**Описание**:  Отправляет группы врагов с постоянной охотой на случайного игрока.
(для остановки использовать Script Handle который лежит в missionNamespace в переменной RT_UNITS_VAR_ENEMY_WAVES_HANDLER).
```sqf
(исполнить на сервере для остановки)

terminate (missionNamespace getVariable [RT_UNITS_VAR_ENEMY_WAVES_HANDLER])
```

**Локальность**: global arguments, global effect

**Environment**: Sheduled* (на сервере)

**Параметры**: 
1. _availableTargets -  Доступные цели для охоты. (default: [] call RT_Utils_fnc_getAllPlayersWithoutCurators)
2. _endless - бесконечно спавнить новую волну, если предыдущий отряд погиб (или остался 1 в группе). (default: false)
3. _safeRadius - радиус в котором нельзя генерировать волну. (default: 200)
4. _maxHuntingDistance - максимальная дистанция до цели, выше которой отряд удаляется, чтобы отряд далеко не шёл. (default: 550)
5. _groupOptions - опции настройки спавная группы.  (см. аргументы BIS_fnc_spawnGroup)  (default: [])
6. _processGroupCode - код, который выполняется после спавна группы, для её дополнительной настройки
```sqf
default:
{
	private _group = _this;

	{
		_x setSkill [ "general", 1 ];
		_x setSkill [ "courage", 1 ];
		_x setSkill [ "aimingAccuracy", 0.15 ];
		_x setSkill [ "aimingShake", 1 ];
		_x setSkill [ "aimingSpeed", 1 ];
		_x setSkill [ "commanding", 1 ];
		_x setSkill [ "spotDistance", 1 ];
		_x setSkill [ "spotTime", 1 ];
		_x setSkill [ "reloadSpeed", 1 ];
		_x setUnitPos "UP";
		_x disableAI "AUTOCOMBAT";
		_x allowFleeing 0;

	} forEach ( units _group );

	_group setSpeedMode "NORMAL";
	_group setFormation "FILE";
}
```

**Примеры**: 
```sqf
[] call RT_Units_fnc_enemyWaves;

[nil, false, 500, 1000, [], { _this setSpeedMode "NORMAL" }] call RT_Units_fnc_enemyWaves;

[[unit1, unit2], nil, 700, nil, nil, { _this setSpeedMode "NORMAL" }] call RT_Units_fnc_enemyWaves;
```

## rt_group_utils
### ==== Checking ====
###  RT_Utils_fnc_hasDLC
**Описание**:  Проверяет есть ли у Игрока **какой-нибудь** DLC из списка. (выполнгяется локально на машине пользователя)

**Локальность**: local arguments

**Environment**: Unsheduled

**Параметры**: 
Список DLC для проверки, есть ли **какой-нибудь** из них у игрока.
```sqf
Доступные значения:
"Zeus" - Arma 3 Zeus
"Karts" - Arma 3 Karts
"Helicopters" - Arma 3 Helicopters
"Marksmen" - Arma 3 Marksmen
"Apex" - Arma 3 Apex
"Jets" - Arma 3 Jets
"Malden" - Arma 3 Malden
"LawsOfWar" - Arma 3 Laws of War
"Tac-Ops" - Arma 3 Tac-Ops Mission Pack
"Tanks" - Arma 3 Tanks
"Contact" - Arma 3 Contact 
"ArtOfWar" - Arma 3 Art of War
"GlobalMobilization" - Arma 3 Creator DLC: GlobalMobilization - Cold War Germany
"SOG" - Arma 3 Creator DLC: S.O.G. Prairie Fire
"IronCurtain" - Arma 3 Creator DLC: CSLA Iron Curtain
"WesternSahara" - Arma 3 Creator DLC: Western Sahara
"Spearhead" - Arma 3 Creator DLC: Spearhead 1944
"ReactionForces" - Arma 3 Creator DLC: Reaction Forces
"ExpeditionaryForces" - Arma 3 Creator DLC: Expeditionary Forces
```

**Примеры**: 
```sqf
["Apex"] call RT_Utils_fnc_hasDLC; // Есть ли у игрока DLC Apex

["Helicopters", "Jets"] call RT_Utils_fnc_hasDLC; // Есть ли у игрока DLC Helicopters ИЛИ Jets
```

###  RT_Utils_fnc_hasACE
**Описание**:  Проверяет есть ли у Игрока мод ACE. (выполняется локально на машине пользователя)

**Локальность**: local arguments

**Environment**: Unsheduled

**Параметры**: 
<Отсутствуют>

**Примеры**: 
```sqf
[] call RT_Utils_fnc_hasACE; // Есть ли у игрока ACE
```

###  RT_Utils_fnc_dontHasACE
**Описание**:  Проверяет отсутствует ли у Игрока мод ACE. (выполняется локально на машине пользователя) **(ФУНКЦИЯ ОБРАТНАЯ RT_Utils_fnc_hasACE)**

**Локальность**: local arguments

**Environment**: Unsheduled

**Параметры**: 
<Отсутствуют>

**Примеры**: 
```sqf
[] call RT_Utils_fnc_dontHasACE; // Отсутствует ли у игрока ACE
```

### ==== Utils ====
###  RT_Utils_fnc_skipTime
**Описание**:  Проматывает время, ускоряя скорость течения игрового времени.

**Локальность**: local arguments

**Environment**: Sheduled* (на сервере)

**Параметры**: 
1. _hours -  какое количество часов промотать

**Примеры**: 
```sqf
[6] call RT_Utils_fnc_skipTime; // время ускорится, прмотается 6 часов, затем вернётся к привычной скорости
```

###  RT_Utils_fnc_timer
**Описание**:  Отсчитывает некоторое время и показывает подсказку об оставшемся времени на экране (hintSilent).

**Локальность**: local arguments

**Environment**: Unsheduled

**Параметры**: 
1. _time - время для отсчёта. (в секундах)
2. _text - текст для подсказки. (%1 заменится на время в формате MM:SS )

**Примеры**: 
```sqf
[120, "You need to defend this position! \n Time Left: \n %1"] remoteExec ["RT_Utils_fnc_timer", 0, true]
```

###  RT_Utils_fnc_stopTimer
**Описание**:  Останавливает таймер, запущенный функцией **RT_Utils_fnc_timer**.

**Локальность**: local arguments

**Environment**: Unsheduled

**Параметры**: 
<Отсутствуют>

**Примеры**: 
```sqf
[] remoteExec ["RT_Utils_fnc_stopTimer", 0, true]
```

###  RT_Utils_getAllPlayersWithoutCurators
**Описание**:  Возвращает список юнитов Игроков, исключая юниты, принадлежащие Зевсам.

**Локальность**: local arguments

**Environment**: Unsheduled

**Параметры**: 
<Отсутствуют>

**Примеры**: 
```sqf
call RT_Utils_fnc_getAllPlayersWithoutCurators; // если на сервере player1, player2, zeus1 то возвращается [player1, player2]
```

###  RT_Utils_getAllCuratorUnits
**Описание**:  Возвращает список юнитов, принадлежащих Зевсам.

**Локальность**: local arguments

**Environment**: Unsheduled

**Параметры**: 
<Отсутствуют>

**Примеры**: 
```sqf
call RT_Utils_getAllCuratorUnits; // если на сервере player1, player2, zeus1 то возвращается [zeus1]
```





