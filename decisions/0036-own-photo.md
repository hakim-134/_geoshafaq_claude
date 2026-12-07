# 0036 — Your own photo: one small JPEG in Postgres, the first tile of the face picker

- **Date:** 2026-12-07
- **Status:** accepted
- **Deciders:** the owner (P1111 4.2: a signed-in player uploads a photo and crops it square; it is
  their face everywhere an emoji was, with a shop frame; guests keep emojis; small in Postgres, no
  new service; the report button covers photos, `shafaq-tools` can take one down); Claude for how,
  in a schtodo run while the owner was away

## Context

The owner, 2026-11-11: emojis were only ever meant for players without a photo, *"something easily
recognisable, distinguishable"*; GeoGuessr gives avatars many ways to change, we don't, *"so we
should give them the option to upload a photo."* Storage: Postgres, a Telegram chat or MinIO; P1111
4.2 chose Postgres. The game drew a face by hand in about twenty places.

## Decisions

1. **One photo per player, 256 × 256 JPEG, in its own table** (`photos`, migration 00026). The
   server decodes what it gets (JPEG, PNG, WebP; at most 1 MB, a side 64–4096 px, at most two
   decodes at once), crops it square at the centre, scales it and re-encodes it. Re-encoding drops
   EXIF, so a phone's GPS never leaves the server. About 15–25 KB a player.
2. **`photo` is a path beside `avatar`** (`/v1/photos/<id>.jpg`, resolved against the API like a
   demo panorama), on `User`, `PublicUser` and `RoomPlayer`, so it reaches every place a face
   goes. The id is new on every upload, so the picture is cached for good and a change shows at
   once. A player in a room gets the new face there at once, like a rename.
3. **Signed-in players only.** Guests keep emojis; their camera tile opens the sign-in sheet
   titled for it ("Rasm qo‘yish uchun kiring"). That is the honest reason to sign in, not a trick.
4. **The photo is the first tile of the face picker** (`/me/edit`), not a screen of its own: a
   camera tile (no photo yet), or the photo itself. The game crops it in a sheet (drag, pinch, a
   round mask, "Tayyor", a 512 px JPEG sent) and it is saved at once. Choosing an emoji and saving
   drops the photo (the profile is saved first), and the page says so before the save
   ("Saqlasangiz, rasm o‘chiriladi."). One face at a time; no spare photo kept: the taste review
   asked to keep it for a player trying an emoji, but a hidden second photo is one more thing to
   explain, and deleting should really delete.
5. **One face component** (`Face.svelte`) draws every face, photo or emoji, inside the bought
   frame; a picture that fails to load falls back to the emoji. The room's result-map pins carry it
   too.
6. **Moderation:** report reason `photo` (offered only when the player has one); `shafaq-tools
   photo-off <player>` deletes it and stops new uploads (the player can still delete theirs),
   `photo-on` lifts that. A ban stays the tool for worse.

## Left as they are

Rare cases the code review found and this task did not cover: a photo moving in a merge of two
signed-in accounts leaves its open reports behind; a reconnect during an upload can show the old
face until the next change; the crop has no keyboard path.
