# Desktop App

The Litescape desktop app shows the 3D viewer in its own window. It also finds your Minecraft instances, installs and updates the mod in them, and has the [Farm Test](Farm-Test) window and a local Test Server.

## Viewer window and waiting screen

While Minecraft is closed, the main window displays the waiting screen where you can install or remove the mod, create a ready-to-play instance, or launch Farm Test and Test Server.

As soon as you start Minecraft in an instance with Litescape installed, the app finds the viewer on ports 8723 through 8732 (checking every 2 seconds) and switches automatically to the 3D viewer. When you close Minecraft, it switches back to the waiting screen.

Once the app has connected to Minecraft on your computer, running `/litweb` or clicking the chat link in game brings the desktop app to the front. If the app does not respond within 10 seconds, the game opens a browser tab.

## More than one viewer window

With two monitors you can keep the 3D view on one and the materials list, or another build, on the other. **File > New Window** (`⌘N` on macOS, `Ctrl+N` on Windows and Linux) opens another viewer window on the view in front. To open a different view in its own window, `⌘`-click it in the sidebar (`Ctrl`-click on Windows and Linux), or highlight it in the command palette and press `⌘Enter` / `Ctrl+Enter`. The palette also has **Open in new window** for the view you're on. A browser tab works the same way already, so the viewer offers this only in the app.

Every viewer window works like the first one. It switches to the waiting screen when Minecraft closes and back to its own view when Minecraft starts again on the same port, reloads by itself if its page crashes, and is listed in the **Window** menu. The second and later windows carry a number in their title, such as "Litescape (2)", so you can tell them apart there.

What each window keeps for itself, and what they share:

| Per window                                | Shared by all windows                   |
| ----------------------------------------- | --------------------------------------- |
| The open view                             | Theme                                   |
| The server it shows (the server switcher) | Language                                |
| Sidebar and details panel open or closed  | Hidden shares                           |
| Details or Shaders tab                    | Zoom (Chromium zooms a whole address)   |

Picking another server in one window leaves the others where they are. A new window starts with the layout you changed last. The window you open from passes its view and server to the new one.

You can have up to four viewer windows open, since each draws its build on the graphics card. At four, **New Window** is greyed out and the viewer says to close one first. Closing a window closes only that one; quitting the app still saves and stops the Test Server first. The app remembers the size and place of the main window (the first one, or the oldest still open after it closes) and reopens with that one window. Farm Test, Test Server and Settings stay single windows.

## Opening schematic files

The app is registered as a viewer for Litematica `.litematic` files, WorldEdit/Sponge `.schem` files (Sponge versions 2 and 3) and structure `.nbt` files (from structure blocks, datapacks and Create) on macOS, Windows (the installer) and Linux (the AppImage, `.deb` and `.rpm`). Any of these opens the file in the [Farm Test](Farm-Test) window, which is the app's schematic viewer:

- Double-click the file, or right-click it and pick Litescape under **Open With**.
- Drop one or more files on any Litescape window, including the waiting screen, or on the app's Dock icon (macOS) or program file.
- If the app is already running, opening another file hands it to the running app instead of starting a second copy.

The app only reads the file. It adds it to the list in the Farm Test sidebar and never moves, renames or writes to it. A file it can't read gets a dialog that says why. Old MCEdit `.schematic` files with numeric block ids aren't supported.

On macOS Litescape registers as an alternate viewer for `.schem` and `.nbt`, so if another app already opens them, pick Litescape under **Open With** or drop the file on the window. A structure file with several palettes (one per variant, like a shipwreck's) shows the first, and the Details panel says how many there are. Structures you save with a structure block live inside your world folder (`saves/<world>/generated/<namespace>/structures`), which the app doesn't scan; open them from there.

On Linux the AppImage only shows up under **Open With** if an AppImage integration tool such as AppImageLauncher has installed it; the `.deb` and `.rpm` register the file type when they install.

## Managing instances and updates

Every time you open or focus the waiting screen, the app scans your launchers and custom folders:

- Supported launchers: Minecraft Launcher (standard and Microsoft Store), Prism Launcher (standard and Flatpak), Modrinth App, and CurseForge.
- Click **Install** to copy the matching Litescape jar for that instance's Minecraft version and download any missing dependencies (Fabric API, MaLiLib, Litematica) from Modrinth. If only dependencies are missing, the button reads **Add missing mods**.
- Click **Remove** to delete the Litescape jar from that instance's `mods/` folder.
- When you update the desktop app to a newer version, it automatically updates existing Litescape jars in your detected instances to match.
- Click **Create Litescape instance** to add a `Litescape` Fabric profile to the official Minecraft Launcher (close the Minecraft Launcher first so it does not overwrite the new profile).

### Custom instance folders (Settings)

Open **Settings…** from the app menu (`⌘,` on macOS, `Ctrl+,` on Windows and Linux) or click **Add instance folder…** on the waiting screen to manage extra game folders that the app did not find automatically. You can remove custom folders from the list in Settings at any time.

## Test Server

The built-in **Test Server** runs a local Fabric server on Minecraft 26.3 with Litescape and Fabric API in an empty flat void world. Farm tests run on it automatically, and you can also join it yourself to test builds and redstone in game.

Open it from the waiting screen (**Test server**) or the app menu (`⌘⇧S` on macOS, `Ctrl+Shift+S` on Windows and Linux).

### Starting and joining

1. On first start, check **I agree to the Minecraft EULA** and click **Start**.
2. The first start downloads the Fabric server, Minecraft 26.3, and Fabric API, which takes about a minute.
3. In Minecraft 26.3, open **Multiplayer**, click **Direct Connection**, and connect to `localhost`.
4. To use commands inside the game, type `op <your name>` in the console box at the bottom of the Test Server window.

Only this computer can join it. It can use up to 2 GB of memory and keeps running with nobody on it, so farm tests run in the background.

### Controls and live metrics

While the Test Server is running, the window displays:

- Live **Tick time** (out of 50 ms, turning red above 40 ms), **Ticks per second** (showing fast-forward speed during sprints), and **Memory** usage, updated every second.
- Quick command buttons: **Day** (`time set day`), **Clear weather** (`weather clear`), **Sprint a day** (`tick sprint 1d`), **Freeze ticks** (`tick freeze`), and **Unfreeze** (`tick unfreeze`).
- A scrolling server log (last 1,000 lines) and a command input box for any server command.
- Click **Open folder** to view the server directory, world files, and `server.properties`.

Quitting the Litescape app cleanly saves the world and stops the Test Server before exiting.

### Java requirement

The Test Server needs Java 25 for Minecraft 26.3. The app searches `JAVA_HOME`, your `PATH`, and the Java runtimes bundled by the Minecraft Launcher, Prism Launcher, Modrinth App, and CurseForge. If Java 25 is missing, start Minecraft 26.3 once in your launcher so it downloads Java 25, or install Java 25 manually.

## Desktop app menu shortcuts

On macOS these items are in the **Litescape** menu, apart from New Window, which is in **File**. On Windows and Linux they are all in the **File** menu.

| Shortcut               | Action                           |
| ---------------------- | -------------------------------- |
| `⌘N` / `Ctrl+N`        | Open another viewer window       |
| `⌘,` / `Ctrl+,`        | Open Settings (instance folders) |
| `⌘⇧F` / `Ctrl+Shift+F` | Open Farm Test window            |
| `⌘⇧S` / `Ctrl+Shift+S` | Open Test Server window          |
