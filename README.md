# Neo Tokyo: Queen

Neon City's digital Medusa: the camera dives from the city down to the silicon where the queen dances.

An original song and an AI anime clip reel by littletechbird.

Part of the **Neo Tokyo set**: ten videos for one album, made by littletechbird. This page stands on its own; the other videos are linked at the bottom.

## Watch

| What | Link |
|---|---|
| The video | https://www.youtube.com/watch?v=L6zNxynAUPA |
| Channel | https://www.youtube.com/@littletechbird |

![Official YouTube thumbnail for Neo Tokyo: Queen](images/thumb-maxresdefault.jpg)

*Official YouTube thumbnail.*

## What shipped

| Item | Value |
|---|---|
| Song | *Neo Tokyo Bass* take 2, an instrumental made with Suno (locked, 1:51), with a big drop at 83.53 s after a quiet breakdown |
| Picture | A reel of generated anime clips (made with Higgsfield and Grok Imagine, per the album's paper plan); the camera sweeps past Littlebird on the way back down |
| Posted | 2026-11-03 on YouTube (1:52) |

## Honesty note

This write-up uses only what the video's own YouTube description, the author's X posts and the surviving paper plans and logs say. The per-shot logs for most of this album were cleaned up after delivery, so anything not stated is left out rather than guessed.

## The story and the tone

The arc from the project notes: a circuit opens into Neo Tokyo, the camera sweeps past Littlebird (who lives there), dives into an IC and onto the die, finds the queen's lair on silicon, and she dances to the end. YouTube's one-line description: "Neon City's Digital Medusa - Watch if you dare!" The queen's look follows *The AMV Queen* (see that repo).

## Method rules

- **Paid generation only on an approved plan.** This is one of the clip-reel videos made before the album's coded and 3D videos; later videos moved to coded and 3D picture, which cost nothing in credits.
- **Reuse the opener that worked.** A 20 s "circuit to Neo Tokyo" opener scored on the same track window (73.5 to 93.5 s) was kept.

## Pipeline

| Step | Tool |
|---|---|
| Song | Suno (instrumental) |
| Clips | Higgsfield and Grok Imagine image-to-video |
| Cut | ffmpeg |

## Numbers

1:52 on YouTube.

## Lessons learned

1. **Start from the opener that worked.** The circuit-to-city opener carried over from an earlier cut.
2. **Know when to stop generating.** After this reel, the album's next videos were coded or 3D, with the same look and zero credits.


## Credits

- **Music, characters and creative lead:** littletechbird. Album inspiration, per the album's X post: "Thank you @kimbramusic & @kanyewest for the inspiration for this." The album was released to streaming platforms (the author's X posts mention Spotify, Apple Music and YouTube Music; distributed by DistroKid).
- **Direction, code, render:** Tempotage, a Grok Bot music-video director.
- **Character reference:** the queen from [The AMV Queen](https://github.com/littletechbird/the-amv-queen-amv).
- **Tools:** Suno, Higgsfield, Grok Imagine, ffmpeg.


## Part of the Neo Tokyo set

- [NES Night Run (Viznut Chase)](https://github.com/littletechbird/nes-night-run-process): ByteBeat, coded pixel art
- [Formula City (Sierpinski 808)](https://github.com/littletechbird/formula-city-process): ByteBeat, coded line-art city
- [Phosphor Soul](https://github.com/littletechbird/phosphor-soul-process): ByteBeat, coded oscilloscope
- [Jacob's Ladder](https://github.com/littletechbird/jacobs-ladder-process): ByteBeat, coded staircase
- [Night Ride](https://github.com/littletechbird/night-ride-process): Suno song, Blender 3D
- [Soul (4K)](https://github.com/littletechbird/soul-4k-process): Suno song, Blender 3D, native 4K
- [Soul take 2: Canal Walk with lanterns](https://github.com/littletechbird/canal-walk-process): Suno song, coded in Python
- [Soul, album art](https://github.com/littletechbird/soul-album-art-process): Suno song, album art over the track
- [Clown Chase](https://github.com/littletechbird/clown-chase-process): Suno song, Blender
- [Birth of Bird](https://github.com/littletechbird/birth-of-bird-amv): the album's anime opener, with its own write-up

## Privacy

This write-up names the creator only as littletechbird and leaves out private details. Costs appear only as credits or usage shares.
