The goal of this page is to create a feature map between TShock 4 and TShock 5 and identify specific areas where TShock 5 should not have a role and where it should. With some luck, it'll act as a little more of a guide on what needs to be implemented in Orion and what will stay in TShock. This project is going to be expansive, though, so it's going to take a bit of time before it's done.

|TShock 4 Feature|In Orion?|Service def. in Orion?|In TShock 5?|Status / Comment|
|---|---|---|---|---|
|Rest API|✔︎||✔︎|Not complete. See https://github.com/NyxStudios/Orion/issues/6. Many routes will be added in both TShock 5 and Orion, but the core implementation will be in Orion. TShock will add routes as necessary (and the services it implements will too).|
|Log system|✔︎|||Not started. Presumably logging will be handled by an Orion service and TShock will deliver its messages to that service. See https://github.com/NyxStudios/Orion/issues/19. Almost all log related config options should be removed from TShock, except maybe a binary "send logs to Orion log service" option.|
|Bans||✔︎|✔︎|To be determined. Not sure if this is supposed to be in AAA or not. If in AAA, not sure if it's supposed to handle user facing entry points or if another plugin should be exposing AAA.|
|Warps|||✔︎|Not migrated. Warp subsystem likely handled entirely in TShock 5, but could be removed and split into another plugin.|
|Regions|||✔︎|Not migrated. Region subsystem likely handled entirely in TShock 5, but could be removed and split into another plugin.|
|Backups|?|?|?|Not sure if this subsystem should be in TShock 5, but will likely remain in TShock 5.|
|Groups||✔︎|✔︎|Not completed. Should be implemented in AAA, but unclear if user facing entry points should be in Orion or if TShock should implement them (commands, for example).|
|Users||✔︎|✔︎|Not completed. Should be implemented in AAA, but unclear if user facing entry points should be in Orion or if TShock should implement them (commands, for example).|
|Item bans|||✔︎|Not migrated. Item bans subsystem likely handled entirely in TShock 5, but could be removed and split into another plugin.|
|Projectile bans|||✔︎|Not migrated. Projectile ban subsystem likely handled entirely in TShock 5, but could be removed and split into another plugin.|
|Tile bans|||✔︎|Not migrated. Tile ban subsystem likely handled entirely in TShock 5, but could be removed and split into another plugin.|
|Remembered position manager|||✔︎|Not migrated. Remembered pos manager likely handled in TShock 5, but should probably be moved into another plugin.|
|Server side characters|||✔︎|Not migrated. SSC likely handled in TShock 5. Could be a separate plugin, but also really hard to do and really easy to screw up.|
|Stat tracker|✔︎|||Not started. Likely handled in Orion as a service. To be completely removed in TShock 5.|
|GeoIP|||✔︎|Not migrated. Likely handled in TShock 5. Could be a separate plugin, but recent rewrites by Enerdy actually have it working.|