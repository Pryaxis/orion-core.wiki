The goal of this page is to create a feature map between TShock 4 and TShock 5 and identify specific areas where TShock 5 should not have a role and where it should. With some luck, it'll act as a little more of a guide on what needs to be implemented in Orion and what will stay in TShock. This project is going to be expansive, though, so it's going to take a bit of time before it's done.

|TShock 4 Feature|In Orion?|In TShock 5?|Status / Comment|
|---|---|---|---|
|Rest API|✔︎||Not complete. See https://github.com/NyxStudios/Orion/issues/6. Operating under the assumption that the implementation in TShock will be removed for TShock 5 once this is done.|
|TShock logging messages|✔︎||Not started. Presumably logging will be handled by an Orion service and TShock will deliver its messages to that service. See https://github.com/NyxStudios/Orion/issues/19. Almost all log related config options should be removed from TShock, except maybe a binary "send logs to Orion log service" option.|