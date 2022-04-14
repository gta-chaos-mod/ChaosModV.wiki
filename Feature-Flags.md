Feature Flags allow you to enable mod features which are either experimental or made primarily for developers. You can enable any of those by creating a file with the corresponding name inside the `chaosmod` folder.

## Available Flags

`.skipintro`: Skips the intro + legal screens on game startup (breaks bink playback)

`.skipdlcs`: Disables the loading of dlcs (will cause some issues with animations)

`.fulldumps`: Generate fulldumps instead of minidumps on game crash

`.enableconsole`: Creates a console which will show any mod logs

`.forcenovotingconsole`: Disables the voting proxy console on debug builds

`.forcefailsafe`: Force enable Failsafe feature regardless of build version

## Deprecated Flags

`.twitchmode`: **NOT REQUIRED ANYMORE STARTING WITH MOD VERSION 1.6!** Enable twitch voting & show twitch tab in config utility

`.twitchpoll`: **DISABLED SINCE MOD VERSION 1.5!** Use Twitch polls for voting