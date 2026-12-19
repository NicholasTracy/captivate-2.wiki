# Saving projects

Captivate stores each show as files on disk. Treat them like any other show file: keep copies, and keep the pair together.

## The two files you always need

When you create or save a project, Captivate writes:

```text
My Show/
  main-room.cap    ← the show (scenes, patch, settings…)
  main-room.cfx    ← the fixture definitions used by that show
```

| File | Plain meaning |
|------|----------------|
| **`.cap`** | Your project: lights, scenes, mixer state, connection preferences stored with the show, and more |
| **`.cfx`** | The fixture library for that project (keep it next to the `.cap`) |

**Always copy both files** when you move a show to another computer or back it up.

Older `.captivate` / `.captivate-fixtures` files still open. The next save updates them to `.cap` / `.cfx`.

## File menu (what to click)

| Menu item | What it does |
|-----------|----------------|
| **File → New Project…** | Start a new show. Choose **Empty Project** or **Default Scenes**, then a folder and name. |
| **File → Load Project…** | Open a `.cap` (or legacy `.captivate`). You can check/uncheck which sections to load so you do not overwrite everything. |
| **File → Save Project** | Save to the current path |
| **File → Save Project As…** | Save a copy under a new name/folder |
| **File → Recent Projects** | Reopen shows you used recently |
| **File → Autosave** | When on (default), Captivate writes the project about every **15 seconds** while a project path is set |

Manual **Save Project** is a full save of every project section Captivate knows how to store, plus the paired `.cfx`.

## What is inside a project (high level)

- DMX patch and fixture types  
- Light scenes, splits, modulation  
- Visual scenes (if you use them)  
- Mixer state  
- Connection-related settings saved with the show (including audio preferences)  
- Performance pads / sliders and one-shots  
- Visualizer streaming settings  

Some things stay on the computer as **app preferences** (theme, recent list, etc.) and are not the whole show file.

## Autosave vs “I never clicked Save”

- With a project path and **Autosave** on, Captivate keeps updating those `.cap` / `.cfx` files in the background.  
- If you have not created/loaded a project yet, Captivate may use a **local recovery** snapshot on that machine only—it is not a portable show. Create a real project before a gig.

## Moving to another computer

1. Copy the `.cap` and matching `.cfx`.  
2. On the new machine, **File → Load Project…** and select the `.cap`.  
3. Re-check [Connections](Connections)—USB ports and Art-Net IPs often differ per computer.

## Fixture library tip

You can also manage a default fixture database separately (**Load / Save fixture database** style actions in the UI). For most users, keeping the project’s `.cfx` beside the `.cap` is enough. See [Community fixture library](Community-Fixture-Library) for shared definitions.

---

## Next steps

1. [The interface](The-Interface)  
2. [Connections](Connections)  
3. [DMX setup](DMX-Setup)  
