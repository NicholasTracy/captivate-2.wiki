# Saving projects

## Project files

A show is saved as a **project file** (`.cap`). Your fixture definitions for that show are stored in a **fixture library file** (`.cfx`) **next to** the project with the same name — for example `MyShow.cap` and `MyShow.cfx` in the same folder.

Keep both files together when copying to another computer.

Older `.captivate` saves still open; Captivate migrates them when possible.

## Save and load

| Control | Action |
|---------|--------|
| Status bar **save** icon | Save to the current path |
| **File → Save As…** | Save to a new location |
| Status bar **load** icon or **File → Open…** | Open a project |
| **File → Recent Projects** | Open a show you used recently |

The project includes:

- DMX universe layout and fixture types  
- Light and visual scenes, splits, motion effects  
- MIDI/keyboard mappings and connection settings  
- Mixer state and most app configuration  

## New project

**File → New Project…** walks you through:

1. Choosing a **template** (optional starting scenes)  
2. Naming the show  
3. Picking where to save the `.cap` file  

## Autosave

Captivate writes **autosave** copies in the background while you edit. You can toggle autosave from the **File** menu.

Treat a manual **Save** before a performance as your source of truth. Autosave helps recover from a crash, not replace intentional saves.

## Fixture library (Universe page)

On the **Universe** page, the **Fixtures** header has tools separate from the project file:

| Button | Purpose |
|--------|---------|
| **Load DB** | Import fixture types from a library file |
| **Save DB** | Write fixture types from this project to a library file |

Per fixture type (while editing):

- **Export Fixture** — save one definition to a file  
- **Share to Library…** — submit to the [community fixture library](Community-Fixture-Library)

To download types others have shared, use **Add** → **Search For Fixture Online**.

## Moving to another computer

1. Copy the `.cap` and `.cfx` files together.  
2. Install Captivate on the new machine.  
3. Open the `.cap` file.  
4. Re-check **Connections** (DMX adapter, Art-Net IPs, MIDI devices).

## Compatibility

Very old save formats may not load. In that case, start a **New Project** and re-import fixtures (**Load DB**, **Import From File**, or **Search For Fixture Online**).
