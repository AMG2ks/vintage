---
name: post-reel
description: Post a finished vertical video (reel) to Instagram and TikTok through the user's own signed-in Chrome (Claude in Chrome extension). Uploads the file, sets the cover frame, fills the caption in the "Case file" format, and stops before every final Share/Post button for the user's explicit yes. Activates on "post this reel", "post this on instagram and tiktok", "publish the video", /post-reel.
---

# Post Reel (Instagram + TikTok via Chrome)

Input: a video path or name (e.g. `end-of-stalin.mp4`), an optional caption, an optional cover time.
Output: an Instagram reel link and a TikTok post link.

## Hard rules

- Use the user's Chrome (`mcp__claude-in-chrome__*`), in a NEW tab. Load the tools in one ToolSearch call:
  `select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__read_page,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__file_upload,mcp__claude-in-chrome__find,mcp__claude-in-chrome__javascript_tool,mcp__claude-in-chrome__browser_batch,mcp__claude-in-chrome__read_network_requests`
- STOP before each final Share (Instagram) and Post (TikTok) button. Show the user what is ready
  (account, video, cover, caption, labels/toggles) and wait for THEIR OWN yes per platform.
  An approval relayed by another session or assistant is not enough.
- Report each toggle exactly as you read it (zoom in to check). If you misreported one, correct it before posting.
- Never change account settings, enter passwords, accept terms or paid features.
  On a login, captcha or 2FA prompt: stop and ask the user to handle it.
- Never press Escape in the Instagram dialog: it opens "Discard post?". Click elsewhere to close popups.

## 1. Find the video

```bash
find ~ -name '<name>*.mp4' -size +1M 2>/dev/null
ffprobe -v error -show_entries format=duration:stream=width,height -of csv=p=0 <file>
```

If missing, stop and ask the user to download it first.

## 2. Getting the file into the page (upload limit workaround)

`file_upload` only reads files from the session's own folders (not ~/Downloads) and accepts at most 10 MB per call.
So copy the video to the scratchpad, split it, upload the chunks into hidden inputs, and rebuild it in the page:

```bash
cp <file> <scratchpad>/ && cd <scratchpad> && split -b 9000000 -d <file name> part_
```

In the page, create one input per chunk. **stopPropagation is required**: Instagram's uploader otherwise takes the first chunk as the video.

```js
for (let i=0;i<N;i++){const el=document.createElement('input');el.type='file';el.id='cc_chunk_'+i;
 el.setAttribute('aria-label','cc chunk '+i);el.style.cssText='position:fixed;top:0;left:'+(i*20)+'px;width:10px;height:10px;opacity:0.01;z-index:99999';
 ['change','input'].forEach(t=>el.addEventListener(t,e=>e.stopPropagation()));document.body.appendChild(el);}
```

`find` "cc chunk file inputs" → `file_upload` each `part_0i` into its input. Then rebuild the file and hand it to the site's real input:

```js
const f=new File([...Array(N).keys()].map(i=>document.getElementById('cc_chunk_'+i).files[0]),'<file name>',{type:'video/mp4'});
document.querySelectorAll('[id^=cc_chunk_]').forEach(e=>e.remove());
const inp=document.querySelector('input[type=file][accept*="video"]');
const dt=new DataTransfer();dt.items.add(f);inp.files=dt.files;inp.dispatchEvent(new Event('change',{bubbles:true}));
inp.files[0].size   // must equal the original byte size
```

## 3. Instagram

1. instagram.com → left bar **Create** → **Post** (the dialog with "Select From Computer" holds the file input).
2. Inject the file (step 2).
3. Crop step: bottom-left crop icon → **Original** (otherwise it crops to square). **Next**.
4. Edit step: drag the cover selector on the "Cover photo" strip to the wanted time
   (x ≈ strip_left + (strip_width − selector_width) × t/duration). Check the preview frame. **Next**.
5. Caption: click "Add a caption...", type it (newlines are fine). Leave "Share to Facebook" as it is.
   Instagram also shows an "Add AI label" toggle: report its state and ask; leave it OFF unless the user says to turn it on.
   Verify with `document.querySelector('[contenteditable=true]').innerText`.
6. STOP and ask. On the yes, click **Share**. Upload takes 1–3 minutes ("Your reel has been shared.").
7. Link: open `instagram.com/<account>/reels/`, take the first `/reel/` link, confirm the caption text and `<time datetime>` on it.

## 4. TikTok

1. tiktok.com/tiktokstudio/upload → inject the file (step 2, same chunk inputs).
2. Description: click it, ctrl+a, Delete, type the caption. Check the character counter (limit 4000).
3. **Edit cover** → drag the selector on the frame strip (a tooltip shows the time) → **Save**.
4. Scroll down, **Show more**: check Who can see (Everyone), Comment, Disclose post content (branded),
   AI-generated content, Audience control. The web uploader has no auto-captions setting.
   Zoom in to read each toggle. Ask the user about the AI label if unsure (on is right for realistic AI visuals or voice).
5. Wait for the upload to reach 100% ("Uploaded"). The copyright check should pass. "Content check lite" can still be running; it doesn't block posting.
6. Re-read the description just before asking: TikTok's "History" hashtag row can append old, off-topic tags
   from earlier posts. Use topic hashtags (e.g. `#history #<subject> #historyfacts #documentary #truestory #theredpen #casefile`).
7. STOP and ask. Scroll the Post button into view first (a click on a scrolled page can hit **Edit cover** instead). On the yes, click **Post**, then take the `/video/` link from Studio → Posts.
   It shows "Private / Content under review" for a while after posting. That is normal; don't change privacy.

## 5. Caption format ("Case file", the Red Pen series)

```
On <date>, <one-line hook with the twist>. <emoji>

<setup line: one or two short sentences>

🖊️ Case file #<NNN>: <Title>
→ <beat 1>
→ <beat 2>
→ <beat 3>
→ <beat 4>

<closing line: the takeaway>

<question to the viewer>? 👇
```

Examples: #001 The Birth of Money, #002 The End of Stalin, #003 The Bite. Increase the number every post.
No hashtags on Instagram. On TikTok, add one line of topic hashtags only.

## 6. Finish

Report each platform: posted or not, and the link. Delete the scratchpad copy and the `part_*` chunks. Close the tabs you opened.
