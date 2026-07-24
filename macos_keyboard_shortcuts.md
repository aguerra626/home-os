# macOS Keyboard Shortcuts We Discussed

This file only includes the macOS shortcuts and settings covered in this chat.

## Switch Between Windows And Desktops

| Shortcut | What It Does |
| --- | --- |
| `Control + Left Arrow` | Move to the desktop/space on the left |
| `Control + Right Arrow` | Move to the desktop/space on the right |
| `Control + Up Arrow` | Open Mission Control and show all windows/desktops |
| `Control + Down Arrow` | Show windows for the current app |
| `Command + Tab` | Switch between open apps |
| `Command + \`` | Switch between windows of the same app |

The backtick key in `Command + \`` is usually above the `Tab` key.

If `Control + Left Arrow` or `Control + Right Arrow` does not work:

1. Open **System Settings**.
2. Go to **Keyboard**.
3. Click **Keyboard Shortcuts**.
4. Open **Mission Control**.
5. Turn on **Move left a space**, **Move right a space**, and **Mission Control**.

## Slideshow For JPG Images

1. Open the folder with the `.jpg` files.
2. Select the images you want.
   - `Command + A` selects all images in the folder.
   - `Command + click` selects specific images.
3. Press `Option + Space` to start a full-screen Quick Look slideshow.

Slideshow controls:

| Key | What It Does |
| --- | --- |
| `Right Arrow` | Next image |
| `Left Arrow` | Previous image |
| `Space` | Pause/play |
| `Esc` | Exit slideshow |

## Silence The Screenshot Sound

1. Open **System Settings**.
2. Go to **Sound**.
3. Open **Sound Effects**.
4. Turn off **Play user interface sound effects**.

Temporary option: mute the Mac before taking screenshots.

## Dock From The Keyboard

| Shortcut | What It Does |
| --- | --- |
| `Control + F3` | Move keyboard focus to the Dock |
| Arrow keys | Move through Dock items |
| `Return` | Open the selected Dock item |

For opening apps from the keyboard, `Command + Space` opens Spotlight. Type the app name, then press `Return`.

## Move Files In Finder

macOS does not usually show a Windows-style **Cut** option for files in the right-click menu.

Use this instead:

1. Select the file or folder you want to move.
2. Press `Command + C`.
3. Open the destination folder.
4. Press `Option + Command + V`.

That moves the item into the new folder instead of copying it.

Related shortcuts:

| Shortcut | What It Does |
| --- | --- |
| `Command + C` | Copy the selected file or folder |
| `Command + V` | Paste a copy into the current folder |
| `Option + Command + V` | Move the copied item into the current folder |

Drag-and-drop also works. If you drag between folders on the same drive, macOS usually moves the item. If you drag to another drive, macOS usually copies it.

## Create A New File In Finder

Finder has **File > New Folder**, but it does not have a built-in **File > New File** option like Windows.

The normal Mac way is:

1. Open the app you want to create the file with, such as TextEdit, Pages, Numbers, or Preview.
2. Create the document there.
3. Save it into the folder you want.

For a quick blank text file, use Terminal:

1. Open Terminal.
2. Type `touch `, including the space after it.
3. Drag the target Finder folder into the Terminal window.
4. Add `/filename.txt` to the end.
5. Press `Return`.

Example:

```sh
touch ~/Desktop/new_file.txt
```

That creates an empty text file.

For a permanent right-click style solution, create a Shortcut or Quick Action named something like **New Text File**. Then it can appear in Finder's right-click menu under **Quick Actions**.

## Terminal And Codex CLI

The Mac terminal app is called **Terminal**. The shell shown in the Terminal window is **zsh**.

In this chat, Terminal showed:

```sh
zsh: command not found: codex
```

That means `codex` is not currently available on the Terminal `PATH`.

Codex is installed inside the Mac app here:

```sh
/Applications/Codex.app/Contents/Resources/codex
```

To test it directly:

```sh
/Applications/Codex.app/Contents/Resources/codex --version
```

To make `codex` work as a normal Terminal command:

```sh
echo 'export PATH="/Applications/Codex.app/Contents/Resources:$PATH"' >> ~/.zshrc
source ~/.zshrc
codex --version
```

After that, start Codex in the current folder with:

```sh
codex
```

Or open Codex for a specific project folder:

```sh
cd ~/Documents/home-os
codex
```

Basic Terminal navigation:

| Command | What It Does |
| --- | --- |
| `pwd` | Show the folder you are currently in |
| `ls` | List files and folders in the current folder |
| `cd folder_name` | Move into a folder |
| `cd ..` | Move up one folder |
| `cd ~` | Go to your home folder |
| `cd ~/Documents` | Go to your Documents folder |

Examples:

```sh
cd ~/Downloads
cd ..
cd Documents
```

Press `Tab` while typing a folder name to autocomplete it.

## Copy A File Path In Finder

To copy the full path of a file or folder:

1. Select the file or folder in Finder.
2. Press `Option + Command + C`.

That copies the full pathname to your clipboard.

Example copied path:

```text
/Users/aguerra/Downloads/example.txt
```

Right-click version:

1. Right-click the file or folder.
2. Hold `Option`.
3. Choose **Copy "[name]" as Pathname**.

To copy the path of the current Finder folder:

1. Go to **View > Show Path Bar**.
2. At the bottom of Finder, right-click the folder name in the path bar.
3. Hold `Option`.
4. Choose **Copy "[name]" as Pathname**.

Terminal shortcut: drag a file or folder from Finder into Terminal, and macOS inserts its path automatically.

## Switch Browser Tabs Reliably

In Safari, use the bracket shortcuts for deterministic tab switching:

| Shortcut | What It Does |
| --- | --- |
| `Shift + Command + ]` | Move to the next browser tab |
| `Shift + Command + [` | Move to the previous browser tab |
| `Control + Tab` | Move to the next browser tab |
| `Control + Shift + Tab` | Move to the previous browser tab |

The bracket shortcuts are usually the most reliable because they trigger Safari's tab commands directly.

If the shortcut does not work, Safari may not be the active app or active window:

1. Press `Command + Tab` until Safari is selected.
2. If needed, press `Command + \`` to switch between Safari windows.
3. Press `Shift + Command + ]` or `Shift + Command + [`.

To jump directly to a tab, try:

| Shortcut | What It Does |
| --- | --- |
| `Command + 1` | Go to tab 1 |
| `Command + 2` | Go to tab 2 |
| `Command + 3` | Go to tab 3 |
| `Command + 9` | Go to the last tab |

If `Command + 1` through `Command + 9` do not switch tabs in Safari, open **Safari > Settings > Tabs** and enable **Use Command-1 through Command-9 to switch tabs**.

## Translate A Whole Page In Safari

Safari can translate a whole webpage only when Safari detects that the page is translatable.

To try native Safari translation:

1. Open the foreign-language webpage in Safari.
2. Look in the Smart Search/address field for the **Translate** button.
3. Click it.
4. Choose **Translate to English** or another available language.

If you do not see a translate option, Safari may not support translation for that page, language, region, or page structure.

Safari may continue translating other pages on the same domain in the same tab after you translate one page. It can stop when you move to a different domain, a different original language, or a new page Safari does not recognize as translatable.

If a language is missing:

1. Open **System Settings**.
2. Go to **General > Language & Region**.
3. Add the language to your preferred languages or check translation language options.
4. Go back to Safari and reload the page.

Important limitation: Safari translation works on webpage text. It usually will not translate text embedded inside images, banners, or screenshots.

If you want the Edge-style experience where the browser aggressively offers to translate most foreign-language pages, Microsoft Edge or Chrome may be more reliable than Safari.

If a Safari translator extension does not work:

1. Open **Safari > Settings > Extensions**.
2. Select the translator extension.
3. Make sure its checkbox is enabled.
4. Click the extension's toolbar button, if it has one.
5. Allow access for the current website or for all websites if you trust the extension.
6. Reload the page.
