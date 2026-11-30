# SimShift Auto-Shift — Setup (GSPro, Infinite Tees, ShotForge)

Moves your SimShift rail automatically when your golf sim software switches between a right- and left-handed player.
Works with GSPro, and with Infinite Tees and ShotForge through the Rela connector.

## Before you start
- SimShift rail powered on, connected to your home WiFi, and showing in your SimShift dashboard.
- Your sim PC and the rail on the **same home network**.
- The **Auto-shift (GSPro)** switch in your SimShift dashboard turned **ON**. (This one switch controls Auto-shift for all supported sim software.)
- Using Infinite Tees or ShotForge? Rela must be running on the same PC as the sim software.

## WiFi setup
Your SimShift rail creates its own setup network the first time it powers on, or any time it can't reach your WiFi.

1. Power the rail. Wait about 30 seconds.
2. On your phone or laptop, join the WiFi network **SimShift-Setup-XXXX** (password: `simshift123`).
3. Open a browser and go to **http://192.168.4.1**
4. Enter your home WiFi name and password, then tap **Save**.
5. The rail restarts and joins your network. Your phone will reconnect to your normal WiFi.

Your phone may say the setup network has "no internet." That's expected, so stay connected.
Works on iPhone, Android, and computers.

**After a power outage or router restart:** if the rail's setup network appears, wait about 10 minutes. The rail automatically reconnects to your WiFi once your router is back. Unplugging the rail and plugging it back in also makes it retry right away.

## Install (about 2 minutes)
1. Create a folder such as `C:\SimShift` and copy `SimShiftAutoShift.exe` and `install_autostart.bat` into it.
2. Double-click **`install_autostart.bat`** and click **Yes** when Windows asks for permission.
   Auto-shift starts now and will start whenever you log in to Windows.

> **Windows or your antivirus may show a warning** the first time. The program is code-signed by SIMSHIFT LLC, but Windows SmartScreen can still warn about new software until enough people have downloaded it. In Windows SmartScreen click **More info → Run anyway**. If your antivirus blocks or removes the file, add an exception for the `C:\SimShift` folder and run `install_autostart.bat` again.

## Use it
- Start your sim software as normal (GSPro, or Infinite Tees / ShotForge with Rela running) and pick a player. When the player's handedness changes, the rail moves.
- If the sim opens on a different side than the rail, switch player once and the rail will catch up.
- To stop the rail moving automatically, turn the **Auto-shift (GSPro)** switch **OFF** in the dashboard. The Full Left / Full Right buttons still work.

## Dashboard status
- **Auto-shift program connected:** green while the program on your PC is running and can reach the rail.
- **Rail last seen:** the last time the rail checked in. If this time stops updating, the rail has lost power or WiFi.

## Stop or restart Auto-Shift
Open **PowerShell as administrator** (search PowerShell in the Start menu, right-click it, choose *Run as administrator*).

- **Stop it completely:**
  `taskkill /IM SimShiftAutoShift.exe /F /T`
- **Start it again:**
  `schtasks /Run /TN "SimShift AutoShift"`
- **Check whether it's running:**
  `tasklist | findstr /i SimShift`
  (no output means it is not running)

The dashboard's **Auto-shift program connected** light turns red about 10 seconds after it stops, and green a few seconds after it starts.

If you only want the rail to stop moving automatically, you don't need to stop the program: turn the **Auto-shift (GSPro)** switch **OFF** in the dashboard.

## Updating AutoShift
This takes about 5 minutes. These steps assume you installed AutoShift in `C:\SimShift`. If you used a different folder, use that folder instead wherever you see `C:\SimShift`.

**Step 1: Download the new version**
1. Go to **https://github.com/simshiftgolf/simshift-downloads/releases**
2. Under the newest release at the top of the page, click **Assets** if the file list isn't showing.
3. Click **SimShiftAutoShift.exe** to download it. If your browser asks whether to keep the file, choose **Keep**.
4. Click **install_autostart.bat** to download it too, and choose **Keep** again if asked.
5. Both files are now in your **Downloads** folder.

**Step 2: Stop the program that is running now**
Windows won't let you replace the program while it's running, so stop it first.
1. Click the **Start** button (the Windows logo at the bottom of the screen).
2. Type **PowerShell**.
3. In the results, right-click **Windows PowerShell** and choose **Run as administrator**.
4. Click **Yes** when Windows asks for permission. A blue or black window opens.
5. Copy this line, paste it into that window (right-click pastes), and press **Enter**:
   ```
   taskkill /IM SimShiftAutoShift.exe /F /T
   ```
6. You should see a message that starts with **SUCCESS**. If it says the process was **not found**, that's fine: the program wasn't running.
7. Leave the PowerShell window open. You'll use it again in Step 5.

**Step 3: Replace the old files**
1. Open **File Explorer** (the folder icon on the taskbar) and click **Downloads** on the left.
2. Select both new files: click **SimShiftAutoShift.exe**, then hold **Ctrl** and click **install_autostart.bat**.
3. Right-click one of the selected files and choose **Copy**.
4. Click in the address bar at the top of File Explorer, type `C:\SimShift`, and press **Enter**.
5. Right-click an empty area in the folder and choose **Paste**.
6. When Windows says the files already exist, click **Replace the files in the destination**.
7. Don't delete `simshift_config.json` if it's in this folder. It holds your settings.

**Step 4: Start the new version**
1. In the `C:\SimShift` folder, double-click **install_autostart.bat**.
2. Click **Yes** when Windows asks for permission.
   If a blue **Windows protected your PC** box appears, click **More info**, then **Run anyway**.
3. A window says **SimShift AutoShift is running**. Press any key to close it.
4. Within a few seconds, the dashboard's **Auto-shift program connected** light should turn green.

**Step 5: Check that the new version is running**
1. Go back to the PowerShell window from Step 2.
2. Copy this line, paste it into the window, and press **Enter**:
   ```
   Select-String -Path "$env:LOCALAPPDATA\SimShift\autoshift.log" -Pattern "AutoShift v" | Select-Object -Last 1
   ```
3. The line at the end shows the version number, for example **SimShift AutoShift v1.0.3**. It should match the release you downloaded.
4. If nothing appears, wait 10 seconds and try again. If it still shows nothing, see **If "Auto-shift program connected" is red** below.
5. You can close PowerShell now.

## If "Auto-shift program connected" is red
Red means the program isn't running, or it can't reach the rail.

1. **Check whether it's running.** In PowerShell run `tasklist | findstr /i SimShift`. No output means it is not running.
2. **Start it.** Run `schtasks /Run /TN "SimShift AutoShift"`. If Windows says the task doesn't exist, double-click `install_autostart.bat` again and click **Yes**.
3. **Don't start the program by double-clicking `SimShiftAutoShift.exe`.** It has to run as administrator, and if it doesn't, it closes by itself right away. `install_autostart.bat` sets this up for you.
4. **Still red after a minute?** Open `%LOCALAPPDATA%\SimShift\autoshift.log`.
   - `Not running as Administrator` or `Windows refused raw capture`: run `install_autostart.bat` again.
   - No log file at all: your antivirus may have removed the program. Add an exception for `C:\SimShift`, then run `install_autostart.bat` again.
   - `No rail found on this network`: the program couldn't find the rail. Check that the rail is powered and on the same network as the PC (step 5). The program keeps looking and connects as soon as the rail shows up.
   - `Found more than one rail`: see step 6.
   - `Can't read simshift_config.json`: the file has a mistake. The message shows the line and an example of the correct format (see **The settings file** below).
5. **Check your network.** Your PC and the rail must be on the same home network, not a guest WiFi or a VPN.
6. **Using more than one SimShift rail on the same network?** The program won't guess which rail is yours. Give each PC its own `simshift_config.json` with that bay's rail IP address (see **The settings file** below). The log lists the rails it found.

## If the rail doesn't move
- Check the rail shows **Online** and **Ready** in the dashboard.
- Open `%LOCALAPPDATA%\SimShift\autoshift.log` and send it to support. The log lists the connections the program watches, and shows a line like `LH reported by ...` each time a player's handedness changes. If you never see that line when you switch players, the sim isn't sending its handedness to the program.
- Using Infinite Tees or ShotForge? Make sure Rela is running and connected to the sim.
- Using an older version? Version 1.0.3 and later find the rail on your network automatically. Download the latest from the Releases page.

## The settings file (optional)
Most setups don't need it: the program finds the rail on its own. Use it only to pin a rail's IP address (for example, more than one rail on the network) or when support gives you an extra setting.

- Create a file named `simshift_config.json` in the same folder as `SimShiftAutoShift.exe` (for example `C:\SimShift`).
- The whole file must be **one** `{ ... }` block. Put every setting inside that one block:
  `{ "mode": "lan", "host": "192.168.1.50" }`
- If your sim or Rela uses a different port, support can give you a setting to add **inside the same block**, for example:
  `{ "mode": "lan", "host": "192.168.1.50", "extra_sources": [{ "name": "My Sim", "port": 1234 }] }`
- To find the rail's IP address, look for **simshift** in your router's list of connected devices. Ask your router to always give the rail the same address (often called a DHCP reservation) so it doesn't change.
- Restart Auto-Shift after changing the file (see **Stop or restart Auto-Shift**).

## Which version do I have?
- The first lines of `%LOCALAPPDATA%\SimShift\autoshift.log` show `SimShift AutoShift v1.0.3` (version 1.0.3 and later).
- Or right-click `SimShiftAutoShift.exe` → **Properties** → **Details** → **Product version**.
