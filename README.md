# ZettelNoteLinks

An Obsidian plugin that creates a new note with a link back to the previous note, perfect for Zettelkasten-style note-taking.

## Features

- **Quick note creation**: Press `Ctrl+N` to instantly create a new linked note
- **Automatic backlinking**: Every new note includes a link to the note you were viewing
- **Immediate rename prompt**: Title the note right away - no timestamp clutter
- **Respects your settings**: New notes are created in your configured default location
- **Customizable spacing**: Configure how many blank lines appear before the backlink (default: 5)

## Installation

### Step 1: Enable the Plugin

This plugin is already installed in your vault at `.obsidian/plugins/zettel-note-links/`

1. Open Obsidian Settings (gear icon or `Ctrl+,`)
2. Navigate to **Community Plugins**
3. If needed, click **Turn on community plugins** (disable Safe Mode)
4. Scroll down to find **ZettelNoteLinks** in the installed plugins list
5. Toggle it **ON**

### Step 2: IMPORTANT - Fix Hotkey Conflict

⚠️ **The `Ctrl+N` hotkey will NOT work until you disable the default "Create new note" command.**

Obsidian's built-in "Create new note" command uses `Ctrl+N` by default. You must remove this hotkey:

1. Open **Settings** → **Hotkeys**
2. Search for "**Create new note**" (this is the core Obsidian command)
3. Click the **X** next to the `Ctrl+N` hotkey to remove it
4. The ZettelNoteLinks plugin's `Ctrl+N` hotkey will now work

**Alternatively**, you can assign a different hotkey to ZettelNoteLinks:
1. In **Settings** → **Hotkeys**
2. Search for "**Create new note with link to current note**"
3. Click the **+** icon and assign your preferred hotkey

## Usage

### Creating a Linked Note

1. Open any note in your vault (e.g., "My Research Topic")
2. Press `Ctrl+N`
3. A rename dialog will appear immediately - type your new note's title
4. Press `Enter` to confirm the name
5. The new note opens with:
   - Your cursor at the top of the file
   - 5 blank lines for writing
   - A link to "My Research Topic" at the bottom

### Example Workflow

You're reading `Debugging the Radiant Wave Update Paradox.md` and have a new insight:

1. Press `Ctrl+N`
2. Name the new note: `Solution - Update Script Refactor`
3. Start writing your idea at the top
4. The link `[[Debugging the Radiant Wave Update Paradox]]` is automatically added at the bottom

This creates a bidirectional connection in your knowledge graph!

## Configuration

### Settings Panel

Access plugin settings: **Settings** → **Community Plugins** → **ZettelNoteLinks**

**Number of newlines**: How many blank lines to add before the backlink (default: 5)
- Increase for more writing space
- Decrease if you prefer the link closer to your content
- Set to 0 to have the link immediately after your text

### Default Note Location

The plugin respects Obsidian's **Files & Links** settings:

**Settings** → **Files & Links** → **Default location for new notes**
- If set to "In the folder specified below" → new notes go there
- If set to "Same folder as current file" → new notes go in the same folder

## Workflow Tips

### Zettelkasten Method
- Use `Ctrl+N` when reading a note sparks a new idea
- The backlink creates a trail of thought through your vault
- Follow links backward to trace how ideas connected

### Trail Notes
- Create sequential notes in `Trails/` folder for deep dives
- Each note links to the previous one
- Build a narrative chain of exploration

### Fleeting → Permanent
- Quick capture fleeting thoughts with `Ctrl+N`
- The backlink shows the context where the idea originated
- Later, refine fleeting notes into permanent knowledge

## Troubleshooting

### Plugin doesn't respond to `Ctrl+N`
→ Remove the hotkey from Obsidian's built-in "Create new note" command (see Installation Step 2)

### Notes created in wrong folder
→ Check **Settings** → **Files & Links** → **Default location for new notes**

### No rename dialog appears
→ Check that the plugin is enabled in **Settings** → **Community Plugins**
→ Try reloading Obsidian (Ctrl+R or restart)

### Link not appearing in new notes
→ Check the "Number of newlines" setting - scroll down in the new note to see the link
→ Increase the setting if you want it closer to the top

## Development

To modify and rebuild the plugin:

```bash
cd .obsidian/plugins/zettel-note-links
npm install
npm run build
# Reload the plugin in Obsidian (Ctrl+R or disable/enable in Community Plugins)
```

## License

MIT
