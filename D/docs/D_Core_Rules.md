"D:\D\docs\D_Core_Rules.md"

# D — Flat 1D List + ID File Browser (Sketch Pad Release — 2026-02-23)

The bit flips. Everything else is scaffolding we choose to keep or remove.

---

## What D Is

D is not a framework. D is not a language. D is a foundation.

D is deterministic. The bit flips or it doesn't. The list holds or it doesn't.
The render is optional. The machine runs blind if it has to.

---

## Core Idea

- Everything is a flat list of integers (IDs)
- Every ID points to an action or a node
- Nodes are stored as INI files — self-describing, human editable, machine readable
- The list is the filesystem — nesting via parent/child IDs in the INI
- View mode (1D / 2D / 3D) is just an integer that tells render how to place the list
- Change = flip a bit or update a value in the list
- Render is optional — the machine runs blind
- Strings never reach the machine — icons carry the human surface, integers carry everything else

---

## The Bit

The bit is the only permanent thing in D.

The icon is the machine surface. The text in the list is the render surface. They are two different things that happen to appear on the same screen. Neither depends on the other to function.

The bit fires and forgets. What the render does with that is scaffolding.

This separation — machine surface from render surface — is the core insight D is built on.
Everything else is a consequence of holding that line.

---

## The Separation

Strings are for humans. They are render layer artifacts.
Every string sent to a machine was a translation step — human readable to machine readable.
That translation layer is where ambiguity lives, parsing errors live, encoding issues live.

In D: icons carry the human readable surface. Integers go to the machine. No translation layer. No hidden tax.

The icon with text baked in is more honest than a string. The visual IS the thing.
The machine never reads the text inside the icon. It follows the integer to the INI. The INI points to the icon. The icon renders for the human.

Pure integers to the machine. That is the one line summary of D.

---

## Scaffolding

The word window implies permanence. A window is part of the building.
Scaffolding is honest about what it is from the start — it goes up to solve a temporary problem and comes down when that problem is solved.

In D, the HTML, the CSS, the browser, the command surface — all scaffolding.
When the scaffolding comes down something should be standing.
In D you know what that something is before you start building: the list, the integer, the bit.

The bit will tell you if the scaffolding held. Listen to it.

---

## Layer Constitution

0. Each level has one job. No level reaches past its neighbor.

1. Primitives live at D. There is one primitive: list.
   Primitives are stateless and do not own UI state.
   They obey instructions and emit events.
   Existence is not contingent on visibility.
   A primitive with display:none is still a primitive.
   A primitive not yet rendered still has a contract.
   Contract = input signals accepted, output events emitted, no internal state, no visibility dependency.
   Primitives never mutate state directly — they emit events that higher layers handle.

2. Components own state.
   They call primitives freely.
   They call other components only if explicitly owned.

3. Composites arrange components.
   They do not draw directly unless acting as visual root.

4. Main owns lifecycle only.
   It forwards messages downward.

5. No upward calls. No lateral hidden dependencies.
   A primitive never calls a component.
   A component never calls a composite.
   Panels never call each other.
   All flow is unidirectional:
   primitives emit upward via messages → components → composites → main.
   Main dispatches downward only.

6. All mutable runtime state lives inside structs owned by a layer.
   No floating variables. No globals except read-only constants.
   State lifecycle: created on component init, updated via messages, disposed on component destroy.

---

## The INI File Is the Node

The INI file IS the node. Delete the file, the node is gone.
No server. No cloud sync. No account. The bit flips locally.

The ID is the join — just like a foreign key in SQLite.
Never shown to the user by default. Never editable by the user directly.
But it does all the structural work underneath.

The INI browser is a view over a graph of files connected by IDs.
You navigate it without ever seeing the IDs directly.
You see names, you see structure — the machine follows integers from file to file.

Because IDs are immutable the user cannot break links by renaming.
Rename a node, move it, change every visible field — the links hold. The ID holds.
The ID is issued first. Everything else gathers around it.

```
[node]
id = 0004
name = clear
action = clear
surface = terminal
icon = 0004.svg
color_l = 100
color_c = 0.000
color_h = 0
parent = 0000
children =
```

---

## Icons

Icons are white by default. Color is math applied at render time — a multiply.
White asset × color integer = rendered color. One asset, infinite color states, zero duplication.

Color is stored in the INI as three OKLCH integers: L, C, H.
OKLCH is perceptually uniform. Move L by 10, the eye sees exactly 10 of change.
The slider is the human interface to the math. The machine gets three numbers.

SVG is the correct format for D icons.
SVG is math — instructions for how to draw at any size. One file, infinite sizes, no asset multiplication.
SVG is text — open in any editor, change the label, save. No tooling required.
SVG supports currentColor — the parent sets the color integer, the icon inherits it. One value controls everything.

Icon files are named by ID: 0004.svg
INI files are named by ID: 0004.ini
The integer ties them. Neither file needs to know the other exists.

---

## View Mode

2D and 3D are not different systems.
They are the same flat list with a different render instruction.
The data does not change dimensionality.
The placement is the math. The node is still just an integer.

View mode is stored as a single integer in the INI.
1 = flat list. 2 = flat plane. 3 = spatial.
Change the integer, the render proc changes what it does with the same data.
The bit does not know which view mode is active. It just flips.

---

## Color

Responsive layout is the same principle as color.
A base unit integer, a scale integer, multiply them — that is your coordinate.
Move the slider, change the multiplier, the math runs, the layout follows.
No breakpoints. No media queries. No framework deciding for you.
Just a number. You move it. The render follows.

---

## File System as INI Nodes

Root node: /project/root.ini

```
[node]
id = 0000
type = root
parent =
children = 0001,0002,0003,0004,0005,9001,9002,9003,9004,9005,9006,9007
view_mode = 2
name = Project Root
```

Example child node: /project/D/input.ini

```
[node]
id = 0001
type = input
parent = 0000
children =
view_mode = 1
name = Input
icon = 0001.svg
color_l = 100
color_c = 0.000
color_h = 0
show_text = 1
```

Load order:
1. Read root.ini → get children IDs
2. Load each child INI by ID → build flat list
3. Apply view_mode integer → render places items

---

## Current List of Known Actions

0001  clear        terminal
0002  copy         terminal
0003  run          debugger
0004  stop         debugger
0005  step         debugger
0006  over         debugger
0007  out          debugger
0008  compile      shader
0009  reset        shader
0010  preview      shader
0011  wireframe    shader
0012  arrange      audio
0013  mixer        audio
0014  loop         audio/anim
0015  snap         audio
0016  keyframe     animation
0017  curve        animation
0018  onion        animation
0019  scroll-lock  output
0020  open         filesystem
0021  copy-path    filesystem
0022  rename       filesystem
0023  delete       filesystem

---

## d-example.html

d-example.html is not a tutorial. It is a working 1D world.

The fixed floor list on the left is immutable — the reference layer.
The command surface on the right is the machine surface — type a command, the bit flips, the output logs it.
The INI panel appears when you type show [id] — the machine surface made visible.
User nodes persist in localStorage. The node is real without a server.

Commands:
  help      show the floor list
  ls        list all nodes
  whoami    show current identity
  bit       show bit state
  add       add [name] — creates a node, assigns an ID, saves to storage
  remove    remove [id]
  rename    rename [id] [name]
  show      show [id] — opens the INI panel
  reset     clear all user nodes from storage

---

## How to Use This Document

1. Copy any INI snippet → save as .ini file
2. Load root.ini → follow children IDs → build the tree
3. Change name / icon / color → save INI → reload → see change in The Forge
4. Flip a bit via action → see render update — or not, headless still works
5. Delete INI → node gone → tree updates

The bit flips.
The list holds.
The view places.
The rest is scaffolding we add or remove.

---

## Upload it to an AI

Click around. Watch the integers in the output.  
If you feel the friction, ask your AI: “Do you feel the friction?”  
Then walk away together and keep reducing.