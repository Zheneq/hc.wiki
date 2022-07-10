# Running
Game server:
* Create a full copy of your client installation (you don't have to copy `Logs` and `Replays` folders)
* Build the project
* Put the dll into `Live\Win64\AtlasReactor_Data\Managed`
* Put files from `Config` folder into `Live\Config`

Then, you are going to need a lobby server.
Current lobby-to-game-server communication protocol is an ad-hoc solution so the process is a little bit janky.
* Check out https://github.com/Zheneq/EvoS/tree/dev
* Replace path in `BridgeServerPrototcol.cs` with path to your game server installation.
* Build the project
* Put `AtlasReactorConfig.json` into `Live\Config` inside your client installation.

Now you should be able to run lobby server via `EvoS.Sandbox.exe` and game server and client via respective `Live\Win64\AtlasReactor.exe`.
Expected behaviour:
* Lobby server opens a console window (see more [here](https://github.com/Zheneq/EvoS/releases/tag/dev-0.2))
* Game server shows loading screen saying "Connected to bridge server"
* Game client loads main menu

Note: tested on x64 build.

# Branches
* `server`: main branch
* `client`: vanilla client code (or as close to it as possible)

# Comments
## At the beginning of the file
* `// ROGUES`: This class has been fully patched with Rogues code
* `// SERVER`: This class has all server-only code wrapped into `#ifdef SERVER`

## Inline
I try to keep everything from both versions of the code. So, if something has been changed between the releases, it is marked with `// reactor` and `// rogues` comments (with the latter block of code usually commented out). 
`// added in rogues` and `// removed in rogues` designate methods, properties, or blocks of code missing in one of the versions completely.
Irrelevant Rogues code is commented out but stays in the file for future reference.
Original code is marked with `// custom`.