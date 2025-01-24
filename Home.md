
# RT Group Compatibility Data
## Примечание 
Unsheduled* и Sheduled* - означает, что функция сама вызовет в нужном Environment.
т.е. если стоит Sheduled*, а функцию вызвали через call, то функция сама вызовет себя через spawn, а если вызвали через spawn, то никаких дополнительных spawn не вызовется и возвращённый Script Handle будет указывать на этот вызов.


## rt_group_ammo
### RT_Ammo_fnc_grenadePickUp
**private функция**

**Описание**: Используется для бросания кастомной гранаты в виде картошки, чтобы её можно было снова поднять и пополнился боезапас картошек. (запускает также ace_advanced_throwing_fnc_pickUp)

 **Локальность**: local args, global effect

 **Environment**: Unsheduled

**Параметры**: 
 1. _helper - pickUpHelper из ace
 2. _player -  игрок, который бросает гранату
 
 
**Примеры**: 

```sqf
[_helper, player] call RT_Ammo_fnc_grenadePickup
```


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
