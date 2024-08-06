# Running
Game server:
* Create a full copy of your client installation (you don't have to copy `Logs` and `Replays` folders)
* Build the project
* * Select `Server Release` or `Server Debug` build configuration.
* * ~~Copy following dlls from `Live\WinXX\AtlasReactor_Data\Managed` into `dependencies` folder or reconfigure your project to use files from the game installation.~~
Binary dependencies are now included but you can still overwrite them if you want to make sure they haven't been tampered with.

![](https://user-images.githubusercontent.com/6827970/212095030-2aa4edbc-db5a-463c-9ba3-e9e7131d05a6.png)
* Put the dll into `Live\WinXX\AtlasReactor_Data\Managed`
* Put files from `Config` folder into `Live\Config`

Then, you are going to need a lobby server.
* Check out https://github.com/Zheneq/EvoS
* Build the project
* Put `AtlasReactorConfig.json` into `Live\Config` inside your client installation.

Now you should be able to run lobby server via `EvoS.Sandbox.exe` and game server and client via respective `Live\WinXX\AtlasReactor.exe`.
Expected behaviour:
* Lobby server opens a console window (see more [here](https://github.com/Zheneq/EvoS/releases/tag/dev-0.2))
* Game server shows loading screen saying "Connected to bridge server"
* Game client loads main menu

Note: tested on x64 build.


# Branches
* `server`: Main branch. You can build vanilla client (or more realistically a version as close to it as possible), modified client, or server using different build configurations.
* ~~`client`: Vanilla client code (or as close to it as possible).~~ No longer updated.

# Comments
## At the beginning of the file
* `// ROGUES`: This class has been fully patched with Rogues code
* `// SERVER`: This class has all server-only code wrapped into `#if SERVER`

## Inline
I try to keep everything from both versions of the code. So, if something has been changed between the releases, it is marked with `// reactor` and `// rogues` comments (with the latter block of code usually commented out). 
`// added in rogues` and `// removed in rogues` designate methods, properties, or blocks of code missing in one of the versions completely.
Irrelevant Rogues code is commented out but stays in the file for future reference.
Original code is marked with `// custom`.