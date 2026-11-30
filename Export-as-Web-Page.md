# Export as Web Page

Export as web page saves the open view as one `.html` file that anyone can open in a browser, without Minecraft, Litescape, a server or an internet connection. Use it to show a build to a friend who doesn't play, or to a player on another server.

## Exporting a view

1. Open the view in the Litescape viewer: your selection, a placement, a shared schematic, or a schematic file in the app.
2. Click the page icon next to **Screenshot** in the top bar, or search for **Export as web page** in the command palette (<kbd>Ctrl</kbd>/<kbd>⌘</kbd> + <kbd>K</kbd>).
3. The dialog lists what the file contains and how big it is. Switch on **World coordinates** or **Notes** if you want them in it.
4. Click **Save file**. The file is named after the view, for example `Iron Farm.html`.

Send the file however you like: chat, email, a USB stick. Litescape doesn't upload it anywhere.

## What the recipient sees

Double-clicking the file opens it in their browser (current Chrome, Edge, Firefox and Safari). It runs the same viewer you use, so they can:

- orbit, pan and zoom,
- slice it by layer, or step through it in survival build order with **Order**,
- hover a block to see what it is, and what a chest or hopper holds,
- click a material to show only that block, and copy the materials list,
- take a screenshot, switch between light and dark, and pick one of the 10 languages.

Build progress, sharing, the server switcher and shader packs need Minecraft, so the exported page doesn't have them. A line at the bottom of the sidebar says it was made with Litescape and links to the website.

## What's in the file

| In the file | Only if you switch it on | Never |
|---|---|---|
| The build's blocks and materials, its name, what its containers hold (items named after their kind, not custom names) | World coordinates. Without them, positions count from 0, 0, 0 at the build's corner. | Player names, UUIDs and skins |
| The block textures the build uses, from the resource pack you're viewing with | Designer notes (shared schematics only) | Contributors, the schematic's author |
| The Litescape viewer itself | | The server's name and address |
| | | The [surroundings](Surroundings) captured around the build |

The file holds the textures themselves, as PNG files from Minecraft or your resource pack. Send it to friends, but don't put it up for public download, and check your resource pack's license if it isn't the default one.

The land around a build can give away where it is as well as coordinates can, which is why surroundings stay out.

## File size

A house-sized build comes to about 0.6 MB, and most of that is the viewer. Big builds compress well, so even a 256×256×256 area of repeated rooms stays under 1 MB. Builds with lots of different blocks in a random mix grow fastest.

The dialog warns you above 10 MB, since most chat apps and mail servers won't take a file that big, and won't make a file above 100 MB. Export a smaller area instead.

## Troubleshooting

- **The page stays empty.** The browser is too old to unpack it. It needs Chrome or Edge 98, Firefox 113 or Safari 16.4 or later.
- **Some blocks are pink and black.** The texture wasn't available when you exported, often a block from a mod. Export again while viewing with the resource pack that has it.
