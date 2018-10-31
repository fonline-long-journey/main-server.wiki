# CustomCall

* `Login <myLogin> <myPassword>` - авторизует клиент
* `Register` - запускает регистрацию на базе __RegParams
* `GetPassword` - возвращает текущий пароль
* `DumpAtlases` - вызывает `SprMngr.DumpAtlases()`
* `SaveLogFile` - пытается сохранить лог чата в файл (возвращает "ОК" если успешно)
* `SaveScreenshot` - пытается сохранить скриншот (возвращает "ОК" если успешно)
* `SwitchIntVisible` - инвертирует `Client->IntVisible`
* `SwitchIntAddMess` - инвертирует `Client->IntAddMess`
* `SwitchShowTrack` - вызывает ` Client->HexMngr.SwitchShowTrack()`
* `SwitchShowHex` - вызывает `Client->HexMngr.SwitchShowHex()`
* `SwitchFullscreen` - вкл/выкл полноэкранный режим
* `MinimizeWindow` - сворачивает окно
* `SwitchLookBorders` - переключает `Client->DrawLookBorders`
* `SwitchShootBorders` - переключает `Client->SwitchShootBorders`
* `SwitchSingleplayerPause` - переключает `SingleplayerData.Pause` (пауза в одиночной игре)
* `SetCursorPos`- вызывает `Client->HexMngr.SetCursorPos( GameOpt.MouseX, GameOpt.MouseY, Keyb::CtrlDwn, true )`
* `NetDisconnect` - вызывает `Client->NetDisconnect()` (принудительный дисконнект)
* `TryExit` - вызывает `Client->TryExit()` (принудительное закрытие клиента)
* `Version` - возвращает `FONLINE_VERSION` 
* `BytesSend` - возвращает `Client->BytesSend`
* `BytesReceive` - возвращает `Client->BytesReceive`
* `GetLanguage` - возвращает `Client->CurLang.NameStr`
* `SetLanguage tag` - устанавливает текущий язык клиента в <tag>
* `SetResolution width height` - меняет разрешение экрана клиента
* `Command commandId arg1 ... argN`: Вызывает [серверную команду](http://docs.fonline.ru/commands.html) с заданными аргументами, возвращает результат вызова.
* `ConsoleMessage message` - вызывает `Client->Net_SendText( <message>, SAY_NORM );`
* `ChangeSlot` - переключает слот основной руки
* `UseMainItem` - использует айтем в основном слоте (в текущем режиме); все равно что клик по нему в GUIMain
* `IsTurnBasedMyTurn` - возвращает "true" (`Client->IsTurnBasedMyTurn()`) или "false" если сейчас ход игрока
* `EndTurn` - завершает ход игрока
* `EndCombat` - завершает пошаговый бой
* `NextItemMode` - переключает режим использования предмета в активной руке
* `GameLMouseDown` - вызывает `Client->GameLMouseDown()` (форсит нажатие ЛКМ?)
* `GameLMouseUp` - аналогично предыдущему (отжатие)
* `NextCursor` - переключается между курсором перемещения и клика (в бою к ним добавляется боевой курсор)
* `IsCurInInterface` - возвращает "true"/"false" если курсор подсвечивает элемент на слое интерфейса
* `TryPickItemOnGround` - принуждает игрока поднять предмет из-под ног
* `ProcessMouseScroll` - вызывает `Client->ProcessMouseScroll()`
* `LMenuDraw` - вызывает отрисовку попап-меню курсора
* `CurDraw` - вызывает `Client->CurDraw()`
* `CurDrawHand` - `Client->CurDrawHand()`
* `SetMousePos x y` - двигает курсор на экранные координаты <x>,<y>
* `SplitDrop itemId` - вызывает окно выбора количества выбрасываемого на SLOT_GROUND стак-предмета 
* `InvItemInfo` - возвращает `Client->InvItemInfo` (инфа о предмете инвентаря под курсором?)
* `IsLMenu` - возвращает "true"/"false" в зависимости от того, вызвано ли попап-меню курсора
* `LMenuTryActivate` - пытается открыть попап-меню курсора