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
* `Command commandId args...`: Вызывает серверную команду с аргументами. `commandId<int>`:
1. COMMAND_EXIT
2. COMMAND_MYINFO
3. COMMAND_GAMEINFO
4. COMMAND_CRITID
5. COMMAND_MOVECRIT
6. COMMAND_KILLCRIT
7. COMMAND_DISCONCRIT
8. COMMAND_TOGLOBAL
9. COMMAND_RESPAWN
10. COMMAND_PARAM
11. COMMAND_GETACCESS
12. COMMAND_ADDITEM
13. COMMAND_CRASH
14. COMMAND_ADDITEM_SELF
15. COMMAND_ADDNPC
16. COMMAND_ADDLOCATION
17. COMMAND_RELOADSCRIPTS
18. COMMAND_LOADSCRIPT
19. COMMAND_RELOAD_CLIENT_SCRIPTS
20. COMMAND_RUNSCRIPT
21. COMMAND_RELOADLOCATIONS
22. COMMAND_LOADLOCATION
23. COMMAND_RELOADMAPS
24. COMMAND_LOADMAP
25. COMMAND_REGENMAP
26. COMMAND_RELOADDIALOGS
27. COMMAND_LOADDIALOG
28. COMMAND_RELOADTEXTS
29. COMMAND_RELOADAI
30. COMMAND_CHECKVAR
31. COMMAND_SETVAR
32. COMMAND_SETTIME
33. COMMAND_BAN
24. COMMAND_DELETE_ACCOUNT
25. COMMAND_CHANGE_PASSWORD
26. COMMAND_DROP_UID
27. COMMAND_LOG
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