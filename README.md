# ⚜ Tiny Realm — a mini RTS

A simple but functional real-time strategy game in the spirit of classic
WarCraft / StarCraft / Command & Conquer, implemented entirely in a **single
HTML file** (`index.html`) with no dependencies — plain HTML, CSS, and
canvas-rendered graphics. No sound, no AI opponent, no multiplayer.

## Play

Open `index.html` in any modern browser, or serve it locally:

```sh
npx http-server .   # then open http://localhost:8080
```

## Features

- **Resource gathering** — workers chop wood from forests and mine gold from
  mines, hauling it back to your Town Hall.
- **Base building** — place Farms, Barracks, Watchtowers, and extra Town Halls;
  workers construct them over time with a ghost-preview placement mode.
- **Unit production** — train Workers at the Town Hall and Soldiers/Archers at
  the Barracks, with build queues, rally points, and a supply cap.
- **Fog of war & exploration** — the map starts hidden; uncover **100% of the
  realm** to win. Watchtowers reveal large areas.
- **Neutral threats** — giant spiders guard the richest gold mines.
- A* pathfinding, drag-box selection, group move orders, minimap with
  camera control, edge/keyboard scrolling.

## Controls

| Input | Action |
| --- | --- |
| Left-click / drag | Select units & buildings |
| Right-click | Move, gather, attack, resume construction, set rally point |
| WASD / arrows / screen edge / minimap | Scroll the camera |
| `Esc` | Cancel placement / deselect |
| `S` | Stop selected units |
| `Space` | Jump to Town Hall |
| `H` | Show help |
