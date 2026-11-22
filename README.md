# Vietnam War Resistance Virtual Museum

**Live site:** https://vietnam-war-resistance.github.io/

A virtual museum exhibit about resistance to the Vietnam War, in the United States and in Vietnam. Visitors enter the building, walk through a lobby, and explore six rooms holding 16 artifacts: primary-source documents, photographs, a protest song, a book, a political cartoon, newspapers, and news footage. Each artifact has a short write-up on its historical significance.

## Exhibits

| Room | Artifacts |
| --- | --- |
| 1 | Tonkin Gulf Resolution · *Tinker v. Des Moines* |
| 2 | Ron Kovic · VVAW patch · Vietnam Veterans Against the War protest |
| 3 | 1963 coup in South Vietnam · MLK's "Beyond Vietnam" speech · Kezar Stadium protest, San Francisco |
| 4 | Thích Quảng Đức · Norman Morrison |
| 5 | "Bring 'Em Home" (Pete Seeger) · *The Armies of the Night* (Norman Mailer) · May Day 1971 protest footage |
| 6 | "Stick 'em up!" political cartoon · My Lai Massacre newspaper coverage · *Fed Up* GI underground newspaper |

The lobby also links to the Curator's Office (about the author) and a two-page list of references.

## Structure

Plain HTML, CSS, and a little jQuery. No build step is needed.

```
index.html            entrance page (zoom animation into the lobby)
pages/                lobby, curator's office, bio, references
rooms/                room-1.html … room-6.html
artifacts/            artifact-1.html … artifact-16.html
assets/images/        lobby/, backgrounds/, artifacts/, curator/
assets/video/         May Day 1971 protest footage
```

## Running locally

Open `index.html` in a browser, or serve the folder with any static server (for example `python -m http.server`).
