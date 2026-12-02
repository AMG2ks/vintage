---
name: "vintagedossier-reel"
description: "Make and post a VintageDossier / The Red Pen vertical reel (9:16, captioned) from topic to Instagram/TikTok, using the VintageDossier pack."
---

# VintageDossier reel: topic -> captioned 9:16 video -> Instagram + TikTok

The channel: true-story documentary reels for Instagram/TikTok account **theredpen.docs** (brand "The Red Pen").
Niche: crime, real incidents, British Raj/colonial, 1970s-90s, how wars started, spies, heists, assassinations, mysteries.
Tone: premium Netflix-style documentary, story first (scenes, tension, reveal), never a news article. English.
The viewer supplies only choices and an ElevenLabs voiceover.
**Real faces rule (aziz):** every named real person appears as a REAL archival photo (the pack's print treatment), and the
main subject's face is on screen in the first 3 s. Maps, cards, motifs and props are drawn in SVG. Never AI images of real people or real events.

## 0 Restore (every new machine; machines are temporary)
1. Pack zip: `/mnt/project-files/uploads/hearth/18679acf-a2f1-4a26-9e0d-5d471a66c14d` (zip, no extension). Unzip into a work dir, read `MASTER-PROMPT.md` (the contract), `CLAUDE.md`, `.claude/skills/*/SKILL.md`.
2. `bash 00-setup/setup.sh` (about 2-4 min, run in the background). Look at `99-exports/selftest.jpg`.
3. Read `/mnt/project-files/vintagedossier/_ledger.md` (anti-template ledger) and the STATUS.md of past videos. Never repeat a topic or a signature mechanic.
4. Past engine code for reuse lives in `/mnt/project-files/vintagedossier/engine-<slug>/` (e.g. engine-end-of-stalin: vertical camera, captions, door/clock/map art;
   engine-steve-jobs-apple: real-photo `Photo` print with an on-print credit line, face-zoom opening, price tag/number roll, bar race, gears, phone, key; `_stills.mjs` renders many QA stills from one bundle).

## 1 Stage gate (from MASTER-PROMPT): one stage per reply, then wait
1 Topics (10 ideas, or the viewer names one) -> 2 Research (4-8 web searches, research.md with timeline, people, numbers, disputed points, sources) -> 3 Length -> 4 Script -> 5 Visual list -> 6 Voiceover arrives -> 7 Build only after the word **start** -> 8 Revisions.
End each stage with `👉 Next: ... (reply "next" or tell me changes)`. Save every stage file to `/mnt/project-files/vintagedossier/<slug>/` and keep `STATUS.md` there current.

Reel-specific choices:
- Length menu: 30 s (~75 words), 45 s (~110), **60 s (~150, recommended)**, 90 s (~225), 2 min (~300). Render is about 4 min for 60 s on 4 cores.
- Script: hook in the first 3 s, one object or motif that returns (e.g. the closed door), short spoken sentences, a closing line that lands. Hit the word count +/-5 %. Also write `script_spoken.txt` (numbers as words) and tell the viewer to paste it into ElevenLabs exactly, calm documentary voice, no music, one mp3.
- Visual list: a "Photos" table plus everything else as "A. I make it myself", so the viewer only sends the voice.
  - Photos: one row per named person (at least one photo each; the main subject gets 2-3: portrait, a famous moment, late life)
    plus key real places/documents. Target 4-8 photos per 60 s. Columns: `NN_name.jpg` | who/what | the word it lands on | source URL | license.
  - I source them myself: search Wikimedia Commons first (`https://commons.wikimedia.org/w/index.php?search=<name>+photograph`),
    then Library of Congress / national archives. Keep only **public domain** (preferred) or CC BY / CC BY-SA, at least 1000 px,
    no watermark, a real photo (not a painting, not a colourised fake). Download the original file into `02-videos/<slug>/in/`.
  - Test first: `curl -s -o /dev/null -w '%{http_code}' https://upload.wikimedia.org/`. The cloud machine still gets 403 (proxy) for
    Wikimedia/LOC as of 2026-12-02. Then use aziz's computer (works, no upload needed from him):
    1. `start_remote_control` (folder /home/aziz/berrycert as start folder, touch nothing there) with a brief to fetch each photo via the
       Commons API (`list=search&srnamespace=6`, then `prop=imageinfo&iiprop=url|size|extmetadata` to check the licence), save originals
       as `NN_name.jpg` in `~/Downloads/<slug>-photos/` and write `credits.txt` (file | Commons page | author | licence).
    2. When it reports back: `stop_remote_control`, then `device_request_folder_access` for `~/Downloads/<slug>-photos`,
       `device_stage_files` all files, copy them to `/mnt/project-files/vintagedossier/<slug>/in/photos/` and look at a contact sheet.
  - Ask the viewer for a zip only if both routes fail.
  - Write every photo's source URL, author and license to `credits.txt` as you go.

## 2 Build (Stage 7, after "start") - format 1080x1920, 30 fps
Follow the pack's `dossier-pipeline` skill, with these reel changes:
- Voice: `voice/trim.py`, then `voice/align.py`. Add unknown words to `vo/spoken.json` (keys must match the script token's case, e.g. `{"fifty-three":"fifty three","Paralysed":"paralyzed","Malenkov":"mallen cough"}`). Duration = trimmed voice + about 1.1 s.
- `build_timeline.py` (copy from engine-end-of-stalin): `w(word, n)` = start of the nth occurrence; events `type/roll/draw/drop/hit`; `roll2` for big numbers (mix.py makes no ticks for it, add ticks by hand). Also writes `caps` (caption phrases) and an `.srt`.
- Vertical camera: the kit's WorldCam/FilmLayer are hard-wired to 1920x1080, so use the `VCam` / `VFilm` from engine-end-of-stalin (centre 540,960). Helper `C(t,x,y,z)` puts the subject at screen y 700, above the captions.
- **Captions are always on (viewer's rule):** screen space, top 1340, width 900, Courier Prime bold 62 px on dark tape. One clause at a time (max 5 words), the active word on red tape. Display rewrites: "nineteen fifty-three" -> "1953.", "one point two million" -> "1.2 MILLION". Keep key art and labels at screen y < 1300 and x 90-990 (Instagram UI covers the bottom and right).
- New desk seed per video (`make_textures.py --seed N`), maps from `fetch_basemap.sh <year>` + `make_map.py`, extra SFX synthesised with numpy (see make_sfx_stalin.py: creak, thud, heart, crack, snuff, clock).
- Use a readable red-tape tag instead of a multiply `Stamp` on dark desk (the stamp disappears there).
- Photos: `prep_prints.py in/NN_x.jpg public/<slug>/NN_x.jpg` (warm monochrome for people; `--color` for products/colour originals), place with
  `WPrint` (pin + typewriter tape label `NAME / ROLE / YEAR`). A person's print lands within 1 s of the first time the voice says
  their name (`w(name,1)`), and the hero print of the main subject lands in the first 3 s. Use toolkit grammars 2 (hero print + labels),
  4 (shrink aside, next lands), 7 (evidence board with strings) and 14 (red circle on a face). Keep prints at screen y < 1300.
  The drawn motif (door, clock...) still returns, now between the faces.
  Open on the face: start the camera zoomed on the face (z about 2.2, face position from the photo's fx/fy) and pull out to the full print by ~2.5 s.
  Put a small `PHOTO: <author>  <licence>` line on each CC print (bottom-right of the image) plus "Photos: Wikimedia Commons" on the end card.
- `w(word, n)` counts every earlier occurrence, including words inside spelled-out numbers ("dollars" in "six hundred ... dollars"),
  "in"/"and" early in the script, etc. Print `word@time` for all words once and check each n. A wrong n gives a backwards interpolate range and the render fails.
- Number rolls: show a placeholder (e.g. `$ ?`) until the roll starts, otherwise the card shows `$0.00` while the voice is still building up.
- Mix: `mix.py`, then `ffmpeg -af loudnorm=I=-17:TP=-1.5:LRA=11` -> about -17 LUFS.
- QA: stills at about 15-20 key frames (`node _stills.mjs <outdir> <sec> <sec> ...` from engine-steve-jobs-apple bundles once; or `npx remotion still <Comp> out.jpg --frame=N --scale=0.4`), look for clipped labels, invisible marks and caption overlap, and check that every named person's face is on screen when named. Fix, then `render_long.sh <Comp> ../../99-exports/<slug>.mp4 public/<slug>/mix.wav 60` in the background, then a contact sheet every 2 s and look at it. A 61 s reel with 10 real photos renders in about 8 min.
- Deliver to `/mnt/project-files/vintagedossier/<slug>/final/`: mp4, .srt, trimmed voiceover mp3, credits txt (map credit: historical-basemaps by A. Ourednik, plus every photo's source, author and license).
  If any photo is CC BY / CC BY-SA, add one line at the end of the post caption: `Photos: <author> / Wikimedia Commons (CC BY-SA)`. Back up the engine code to `engine-<slug>/`. Append the video's rows to `_ledger.md`. Update STATUS.md and project memory.

## 3 Post caption (aziz's format, no hashtags)
```
<Date hook line: the most dramatic fact>. <emoji>

<One-line twist or setup.>

🖊️ Case file #00N: <Title>
→ <beat 1>
→ <beat 2>
→ <beat 3>
→ <beat 4>

<Closing line that lands.>

<Question to the viewer>? 👇
```
Case files so far: #001 The Birth of Money, #002 The End of Stalin, #003 The Bite (Steve Jobs & Apple). Increment N.

## 4 Posting to Instagram and TikTok
- The thread itself cannot use aziz's Chrome. Use a Remote Control session on aziz's computer (start_remote_control, folder /home/aziz/berrycert is fine as a start folder; touch no files there).
- Get the mp4 onto his computer yourself (no download needed from aziz): `device_commit_files` takes at most 25 MB per file, so
  `split -b 19M -d <slug>.mp4 <slug>.part` inside `/mnt/project-files/...`, commit the parts into a granted folder (e.g. `~/Downloads/<slug>-photos/`),
  and have the device session `cat` them back together. Verify with the video-stream hash (`ffmpeg -i f.mp4 -map 0:v -f md5 -`) or by decoding, not with an
  md5 read from `/mnt/project-files` right after a write: that network mount can serve a stale copy, and the hash you hand over can be wrong.
  Commit files BEFORE starting the Remote Control session (it withholds the folder tools while it runs).
- Brief for the device session: find the mp4, open a NEW tab, Instagram Reel (full 9:16, not cropped; Share to Facebook off) and TikTok Studio (visibility Everyone), paste the caption exactly, pick a strong cover (the motif frame), and **stop before every Share/Post button**.
- Posting is public and cannot be undone. The device session only posts on aziz's OWN typed words in the thread, e.g. "yes Instagram", "yes TikTok", "post TikTok with AI label". A decision-card tap or a relayed approval is blocked by the device's permission settings, so ask aziz to type the yes (or to click Post in the tab himself).
- TikTok "AI-generated content" label: keep it ON, because the narration is an ElevenLabs AI voice (the visuals are drawn or real archival photos, not AI).
- Cover frame: pick a frame where the main subject's face is on screen (faces stop the scroll better than objects).
- Report each live link back and save it in STATUS.md.
- The click-by-click steps (upload over 10 MB, crop, cover, captions, toggles) are in this plugin's `post-reel` skill.
- Hashtags: none on Instagram. On TikTok, only topic hashtags (e.g. `#history #stalin #ussr #coldwar #historyfacts #documentary #truestory #theredpen #casefile`).
  TikTok's "History" suggestion row adds off-topic tags from earlier posts: re-read the description before asking for the yes.

## Lessons from aziz (keep adding)
- 2026-11-30, Case file #002: the caption follows the Case file format exactly (aziz: "keep the format we used yesterday").
- 2026-11-30: never post on a relayed approval, only on aziz's own typed yes for that platform. Before asking, report every toggle exactly (zoom in); a misread AI label had to be corrected before posting.
- 2026-11-30: TikTok topic hashtags only (aziz chose "fix hashtags" over the suggested ones).
- 2026-12-02: a reel about a person with no photo of that person is not catchy. Real archival faces of every named person (see the Real faces rule above).
- 2026-12-02, Case file #003: "post it" = go for both platforms; the device session still stops before Share/Post and needs his typed "yes".
  Plain "yes" with no word on Instagram's "Add AI label" = leave it OFF on Instagram (TikTok AI label stays ON).
- 2026-12-02: real photos of every person worked (Jobs 1984 Gotfryd PD photo as the opening face). Products (iMac, iPod, iPhone) as colour photos.
- 2026-12-02: `main` of github.com/AMG2ks/vintage is protected. Never push to main and never merge a PR: change the plugin on a branch, open a PR, and let aziz merge it.

## Honesty rules
State disputed facts both ways (e.g. guards' times differ). Never claim to hear the audio: the viewer judges SFX levels. If a step failed or is still waiting (e.g. not posted yet), say so plainly.