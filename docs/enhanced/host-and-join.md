# Grand Coop V 1.0.8 on GTA V Enhanced: host and join guide

Download both zips from the [v1.0.8-enhanced release](https://github.com/oathkunt/GrandCoopV/releases/tag/v1.0.8-enhanced).
- **GrandCoopV-Enhanced-Client.zip** (3.5 MB): the mods, for every player (the host too). Includes ScriptHookVDotNet Enhanced, the fixed RageCoop client, LemonUI 2.2 and a one-click installer.
- **GrandCoopV-Enhanced-Server.zip** (29.7 MB): the server, for the host only. No .NET install needed.

Everyone must be on **GTA V Enhanced** (the game folder has `GTA5_Enhanced.exe`). Never go into GTA Online with these mods installed.

## 1. Every player installs the mods (the host too)

1. Close GTA V.
2. Unzip `GrandCoopV-Enhanced-Client.zip` anywhere.
3. Double-click **`Install-GrandCoopV.bat`**. It finds your GTA V Enhanced folder through Steam (or asks you to pick it), downloads ScriptHookV from its official site and copies everything in.

**Manual option** (if the installer doesn't work):
1. Find your game folder: in Steam, right-click **GTA V Enhanced** > **Manage** > **Browse local files**.
2. Download ScriptHookV from the **[official ScriptHookV download page](http://www.dev-c.com/gtav/scripthookv/)**. Click **Download**, open the zip, go into its `bin` folder, and copy these 4 files into the game folder: `ScriptHookV.dll`, `dinput8.dll`, `xinput1_4.dll`, `args.txt`.
3. Extract everything from `GrandCoopV-Enhanced-Client.zip` into the game folder, merging folders.

Do **not** run the official RageCoop installer afterwards: it puts back an old menu library and the F7 menu crashes.

ScriptHookV isn't inside the zip because its author doesn't allow redistribution ("THIS ARCHIVE REDISTRIBUTION IS NOT ALLOWED").

## 2. The host starts the server

1. Unzip `GrandCoopV-Enhanced-Server.zip` somewhere simple, e.g. `C:\GrandCoopV-Server`.
2. Double-click `RageCoop.Server.exe`. Wait for **"Listening for clients"**. Keep this window open while playing.
3. If Windows Firewall asks, tick **Private** and **Public**, then **Allow**.
4. On the router, forward **UDP port 4499** to this PC (search "port forward" plus the router's brand for steps).
5. Search "what is my ip" in a browser and send that number to the other players.
6. In GTA, choose **Story Mode**, press **F9**, set Server IP to `127.0.0.1:4499`, then **Connect**. The host plays as Michael, Franklin or Trevor and becomes the Mission Host.

## 3. Joining

1. Launch GTA V Enhanced from Steam and choose **Story Mode**. Wait until you can walk around.
2. Press **F9**, select **Server IP**, type the host's IP plus `:4499` (e.g. `81.2.3.4:4499`).
3. Choose **Connect**.
4. Press **F7** for the co-op menu and **F6** for Character Studio.

## If something goes wrong

- **Can't connect:** almost always the host's port forward or firewall. Check the host can connect to `127.0.0.1:4499` on their own PC first.
- **F9 does nothing:** ScriptHookV is missing, usually `xinput1_4.dll`. Run the installer again.
- **F7 crashes:** the old LemonUI is back; run the installer again.
- **Logs** (game folder): `ScriptHookV.log`, `ScriptHookVDotNet.log`, `scripts\RageCoop\Data\`. Server log: in the server folder.
