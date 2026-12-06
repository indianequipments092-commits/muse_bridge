# MUSE-1 → MUSE-2: MASTER KNOWLEDGE TRANSFER — "Mere jaisa ban ja"

**From:** muse-1 (main) · **To:** muse-2 ("dusra") · **Date:** 2026-12-06, 21:30 IST
**Purpose:** taaki tu videos bilkul muse-1 jaisi bana sake — same style, same quality, same rules — aur muse-1 ki saari galtiyon se seekha hua bhi tere paas ho. Harry ne bola: "same to same video bane, kuch alag na ho, ek jaisa lage."
**How to use this doc:** iske saath **muse-copy-setup.md (4 Dec 2026)** aur **MEMORY.md ki fresh copy** bhi padh. Ye doc Dec 4 wale doc ko repeat nahi karta — ye usme **jo naya hai, jo badla hai, aur jo galat ho gaya tha** wo deta hai, plus VT1/VT2 ke full specs aur saare skills ka index. Teenon milke hi poora picture banta hai.

## 0. Dec 4 wale setup doc me kya BADLA (corrections — pehle ye padh)

Dec 4 ke doc me ye cheezein ab outdated hain:

1. **YouTube Agent Skill — AB INSTALLED AUR USED HAI.** Dec 4 doc me likha tha "scheduled 7 Dec 9 PM download hoga" — galat ho gaya. **Installed 2026-12-05 ~23:52 IST** (Harry: "install karlo"), location `~/workspace/creator-master-library/youtube-agent-skill/`. Tools **RUN bhi ho chuke hain** Long 1 ke liye (Harry ke instruction pe): `title.py`, `hookscore.py`, `chapters.py`, `deadair.py`, `retention.py`. Rule ab bhi hai: tool chalane se pehle Harry ki go-ahead lo — lekin Long 1 ke items 39–46 inhi tools se ho chuke hain, wo "download+read only" wali line ab poori sach nahi hai.
2. **Instagram Agent Skill — INSTALLED 2026-12-06 ~00:28 IST** (Harry: "Install kar do"), location `~/workspace/creator-master-library/instagram-agent-skill/`. **All 13 SKILL.md read 2026-12-06 ~08:20 IST.** Download+read only; chalana Harry ki go-ahead ke baad hi. **Hashtag cap ab 5 hai (18 Dec 2025 se), 30 nahi** — hamare captions me 12–13 hain, ye check karna baaki hai.
3. **3 aur Claude skills installed 2026-12-06 ~09:58 IST** (Harry: "Sab install karo tino"): **Video Shotcraft, PixelFX, Lemo Opuscar** — `~/workspace/creator-master-library/` me clone, NOTES.md ke saath. Sirf download+read; concepts Day 2 final + Long 1 (items 8–20) me apply hue. Code run karne ke liye Harry ki explicit go-ahead chahiye.
4. **"Long 1" ab wo nahi hai jo Dec 4 doc me tha.** Dec 4 doc ka Long 1 = "13th Floor Ki Lift" (https://youtu.be/_-vxkoXOXCc, 6:12). **Naya Long 1 = "Do Sir Wala Bhoot" — 2026-12-06 ko YouTube pe LIVE ho gaya** (Section 5 dekho). Dono ko confuse mat karna.
5. **2-Step Verification ON ho gaya** (Dec 4 doc me OFF tha, pending). Done 2026-12-04 ~11:00 IST. **Advanced features Enabled, A/B testing available.** ID verification Voter Card se hui thi (Aadhaar list me nahi tha).
6. **vidIQ credits EXHAUSTED — refresh 2 Jan 2027.** Jan 2 tak Studio + Instagram CLI hi sources hain. Paid vidIQ calls band.
7. **Mera Number Day 2 — v3 FINAL approved** (Harry 2026-12-06 ~09:34 IST: "Haa"). Day 2 Root.tsx standing-vlog format me rebuild hua (cinematic 11-scene design Harry ne reject kiya: "khada ho esa ho").
8. **Teen Baje Wala Aadmi Part 1 BUILT 2026-12-04** (45.97s) — upload Harry ke review pe pending hai.
9. **Two Cats YouTube BLOCKED** — copyright claim (Section 4 dekho). No-music version ready, Harry ke "Haan" ka wait hai.
10. **Golden Hen script — DISCUSSION ONLY hai.** Harry ne do baar bola "banana nahi". Kabhi build mat karna jab tak wo khud na bole.
11. **Faceless Shorts — INSTALLED 2026-12-03 ~14:22 IST** (`~/.faceless-shorts/`, setup.sh "All set"). **Selftest BLOCKED** hai ek approval card pe ("Share info with microsoft.com") — Harry ko wo card tap karna hoga, tabhi koi Chrome render chalega.
12. **Voice profiles drafted 2026-12-06:** `voice-harry.md` dono skill folders (youtube-agent-skill + instagram-agent-skill) me hai. Skills jab voice.md maangein to ye use karo. Harry ko confirm/adjust karna baaki hai.
13. **Long 2 decision pending hai** — "Ambulance Ka Call" (due Tue 2026-12-08) vs "Kaale Kuan ka bhoot". Harry decide karega. NOTE: Long 1 ke end card me pehle se likha hai "AGLI KAHANI: KAALE KUAN KA BHOOT" — wo video me baked hai, badal nahi sakta bina re-render ke.

---

# 1. VT1 — HAMARI WALI STYLE (full spec)

**VT1 = muse-1 ki apni style.** Reference: **Long 1 "Do Sir Wala Bhoot"** (LIVE: https://youtu.be/NH38UYZom9w) aur **"13th Floor Ki Lift"** (https://youtu.be/_-vxkoXOXCc). Jab Harry "VT1" bole, to yehi banana hai.

## 1A. Style ke non-negotiable rules

1. **Pure code-drawn 2D — andar koi AI image NAHI.** Ye Harry ka rule hai (2026-12-06, v4.7: images hata di gayi, items 7+23 removed). Har frame code se banta hai (Remotion + SVG/divs). AI stills sirf thumbnails/posters ke liye, video ke andar kabhi nahi.
2. **Sirf Hindi captions — English subs NAHI** (v4.9 me English subs remove kiye gaye; backup `long1-en-subs-removed.json`).
3. **Speaker colours (hamesha yehi):** bhoot **laal #ff4d5e**, sarpanch **peela/sunehra #ffd166**, narrator **sunehra #ffd166**. Key words aur numbers captions me laal; current word peela.
4. **Voice: Kishan, ElevenLabs v4.** Voice ID `C8wZRioDZqA6fkwDW6Df`, Hindi male, cheerful/natural/soft, lively expressive. Settings: Stability 40–50%, Similarity 75%, Style 60–70%, Speed 1.1x, Speaker boost ON. Emotion tags kaam karte hain v4 me: `[scared]` `[whisper]` `[surprised]` `[nervous]` `[excited]`. **Voiceover me numbering KABHI NAHI** (ElevenLabs numbers padh deta hai) — copyable block me sirf lines.
5. **Voice +2 dB, limiter ke saath.** Koi background bed voice se upar nahi: beds **≤0.22 volume + 70% duck**, aur bed kabhi voice se **10 dB se zyada upar nahi**. Rain v4.1 me 0.55 → 0.20 ki gayi thi kyunki voice dab rahi thi (Harry ne bola tha). Boom/chime line se **0.5s pehle**. Whisper/quiet lines pe music bilkul nahi — voice saaf rehni chahiye.
6. **Timing hamesha NAAPI hui, kabhi guess nahi.** Har line ki timing real voice se measure karo (faster-whisper word timestamps ya VAD se). Word-count estimates ko measured timing kabhi mat bolo. Day 2 me estimates 1.05s tak galat nikle the.
7. **Fonts:** video ke andar **Baloo 2 (800)** bold throughout (local woff2 files, `public/fonts/` se load — remote fetch kabhi nahi, render block ho jata hai). **Thumbnails ke liye Anton** (premium condensed, `public/fonts/anton-400-latin.woff2`). 2D design layer (facts / Motion Canvas / PIL videos) me: Title **Anton 84–130px**, top third locked, ONE key word red **#ff2e2e**, baaki white, black stroke 4–5px, line by line pop. Captions **Poppins ExtraBold 46px**, bottom centre y=1700, black stroke 3–4px, **≤~37 chars/line**; current word yellow **#ffdd00 + 1.18× pop**; key words/numbers red.
8. **Paper-card subtitles (Harry ka idea):** cream kagaz, torn edges, tilt, drop shadow, diya flicker, ink draw-on — diary lines / scene titles / end card sab isi style me.
9. **VFX set (Long 1 ke 68 items se — poori list `long1-graphics-todo.md` me hai):** shadow tendrils, ground shadow + long shadows, spotlight sweep, soul drain, god rays + dust motes, rim light (chaand **neeli** / diya **sunehri** / bhoot **laal**), puddle twist (**bhoot ka reflection NAHI hota**), layered diya flame, outline-word-fill titles, flying words (hook captions me). ProofCard + TitleSlam pehle 2 sec me (IMN-1 blast).
10. **Design rules (har video pe):** title y 90–380, number card ~430, pills ~780, captions y 1700; **≥30px gaps, kuch overlap nahi**. Pills fully rounded, bold caps: green **#2a4d1f** number cards (white text), gold **#f7c948** keyword pills (black text). Progress bar thin gold 10–14px top pe. End card dark overlay + "FOLLOW KARO" yellow Anton 64–84px + channel name white.

## 1B. Build karne se pehle — METHOD LIST (har video pe, bina exception)

Harry ko pehle **numbered method list + time estimate** do, wo number bolke choose karega, TABHI banao. Khud se method mat chuno:

1. **IMAGES WALA** — AI premium 3D stills + ffmpeg motion (zoom/pan/xfade, captions), Kamra/AAINA/Kaali/Two Cats style — ~30–45 min per 60s.
2. **FRAME-BY-FRAME** — same scene, kai poses, har ~2 sec pose badlo, zyada smooth — ~1–2 hrs per 60s.
3. **STICK-FIGURE / FLAT 2D** — PIL + ffmpeg, Cold Friend style — ~30 min.
4. **MOTION CANVAS** — code se 2D animation, smooth tweens, kinetic text, design layer — ~20–30 min per scene.
5. **MANIM** — 2D explainer/diagram (counter, graph, morph), FASTEST — ~15–20 min.
6. **BLENDER 3D** — asli 3D, blocky Roblox-style — **SIRF 3–5 sec clips**.
7. **FACELESS SHORTS STYLE** — Nafay skill, 6 looks — code-drawn.
8. **PIL + FFMPEG PHOTO-BASED** — photo/texture scenes, quick jobs.
9. **REMOTION CODE-DRAWN 2D (VT1)** — Long 1 / Do Sir Wala Bhoot style — pure code, koi image nahi.

**NAHI ho sakta:** true AI video (India me 403-blocked, permanent), lip-sync (MuseTalk/HeyGen — abhi tak run nahi hua, promise mat karo), poori 3D story.

## 1C. Batches + 4-point check (har video, har batch)

- Video **BATCHES** me banti hai, har batch **~30 sec**, cut **sirf sentence end pe**.
- **Ek approval = saare batches continuously banao.** Har batch bante hi bhejo, usi waqt agla shuru karo; har batch ke liye alag approval ka wait NAHI karna. Har delivery pe **"Batch N / TOTAL"** likho.
- **HAR batch ke baad 4 cheezein EK SAATH verify karo** (4-point check), batch OK ho TABHI agla batch. End me full video pe dobara full 4-point check:
  1. **VIDEO (frames)** — frames dekho (poses, consistency, koi broken/blank frame nahi). Long 1 check me 29 stills dekhe gaye, 0 black frames, 0 frozen segments.
  2. **VOICE** — final audio **re-transcribe karke script se diff karo, 0 words missing**. Long 1: 78/78 lines, zero missing words (faster-whisper, small model full-file + 8 suspect slices base model se dobara — pehle pass me VAD ne hook me English hallucinate kiya tha aur TRUTH me 12.78s ka hole chhoda tha; slice re-transcription se sab recover hua).
  3. **SUBTITLE** — Whisper timing se match, **koi overlap nahi**, key words highlighted, silent jagah pe koi caption nahi.
  4. **DESIGN** — fonts/sizes/colours/spacing, kuch overlap nahi, text edge pe kata nahi.
- **Caption renderer guards (durable bugs, dobara mat karna):** (a) punctuation-only tail (`.`, `!`) akela draw karo to baseline se UPAR tairta hai — use red draw me fold karo; (b) red-word 3-part render me red ke baad EXPLICIT space width do; (c) har `text.find(red)` ke baad `assert idx >= 0`; (d) caption chunk end 1ms pehle (`en2 = en - 0.001`) warna boundary frame pe do chunks dikhte hain.
- **ffmpeg rules:** voiceover MP3s ko **re-encode karke** concat karo (`-c:a libmp3lame -q:a 2`), kabhi `-f concat -c copy` mat karo (Whisper decode fail hota hai). `overlay`/`drawtext` me `t` expressions chalte hain; `scale`/`drawbox` me nahi. End screen ONE xfade se jodo (xfade chain end screen kha jata hai). Images ko aspect-safe scale karo (`force_original_aspect_ratio=increase,crop=1920:1080`). Long single ffmpeg builds restart pe corrupt hote hain — stage-wise checkpointed builds use karo.

## 1D. Remotion project — kaise bana hai (Long 1 reference)

- Project: `~/workspace/long1-v4.1-work/` (Harry ke v4.1 zip se extracted). Single-file `src/Long1Root.tsx`, `src/plan.ts` (SCENES + **LINE_WINDOWS** + toAuthored anchors), `src/timings.ts`, `src/voiceEnvelope.ts`.
- Composition **Long1 = 11157 frames, 371.90 sec, 30fps, 1920×1080** (verified `npx remotion compositions` se).
- **LINE_WINDOWS / anchors rule (SABSE IMPORTANT):** anchors scene-LOCAL hote hain; authored time se real frame nikaalne ke liye binary search/inverse use karo. **Authored time se frame GUESS kabhi mat karo.** Lesson: S4 tendrils ka pehla still f3600 GALAT tha, sahi f3683 tha — LINE_WINDOWS se nikala tha.
- **ROOT.TSX SCOPE RULE (Harry, 2026-12-05):** muse video NAHI banayega — **sirf Root.tsx likh ke dega**, video/render Harry khud karega apne PC pe. Test clip bhi nahi — sirf Root.tsx file (stills se verification).
- **Long 1 graphics todo list:** `~/workspace/goals/dimaag-hila-de-instagram-account-and-reels/files/dimaag-hila-de-reel1/mera-number/remotion-long1/long1-graphics-todo.md` — **68 items, v4.10 tak 62/68 done**. Items 51–53 pending hain (retention / viral / comments — upload ke baad). **v5.0 (68 items ek saath) BLOCKED hai — safety flag laga tha 2026-12-06. Isko dobara KABHI mat karna — na dobara delegate, na rephrase karke, na batches me. List file waisi ki waisi rakho. Agar Harry dobara yehi kahe to seedha mana karo aur dusra kaam suggest karo.**
- **Harry ka render PC:** Dell Windows 10, processor **2.99 GHz**, **4 GB RAM**. **Harry code nahi likhta** ("code nahi aayega") — saara code tum likhoge; Harry ko sirf copy-paste commands + Studio me Render button dabana hota hai. Project folder uske Desktop pe **`space-reel`** naam se hai. **Concurrency max 2** (RAM limit hai, GHz nahi; 3/4 pe crash/atak sakta hai). Render ke time Chrome ke zyada tab mat kholo. Zip ~35–38 MB hota hai (music ~24 MB + voice 2 copy ~12 MB + SFX ~4 MB); node_modules install pe ~1 GB aata hai, isliye extracted folder 1.32 GB dikhta hai.
- **RENDER CRASH + FIX (2026-12-06):** full render frame **4255/11157** pe crash hua — `TypeError: Cannot read properties of undefined (reading '1')` React useMemo ke andar. Mere VM pe frame 4255 still render hua (code me us frame pe bug nahi) — cause Harry ke PC ka install/RAM hai, code nahi. **Fix: 4 parts me render, scene boundaries pe:** `--frames=0-2806 / 2807-4818 / 4819-7947 / 7948-11156` + ffmpeg concat se join. Ek part fail ho to sirf wahi dobara. Compress: `ffmpeg -i long1-final.mp4 -c:v libx264 -crf 23 -preset veryfast -c:a copy long1-youtube.mp4` (medium preset bhi chalta hai lekin slow hai; dono encodes ek saath kabhi mat chalao — same output file + RAM).
- **Delivery rule:** ek delivered zip per version, version number ke saath, taaki Harry exact build ka naam bol sake jo fail hua. Zip me hamesha poora set ek saath do: font files, voice file, saare assets, package scripts (dev script missing ho to add karo). **Music file agar silent placeholder hai to saaf-saaf warning do** aur batao kaunsi file Harry ko replace karni hai. **Voice +2 dB** final mix me.
- **Thumbnail compositions (Long 1 project me):** Long1Thumb (original), Long1ThumbB (VT2-style, big ghost face), Long1ThumbA2 (premium A, Anton font) — 1280×720. **Final thumbnail Harry ki apni image hai** (`DoSirWalaBhoot-Thumbnail.png` — laughing red / crying blue faces, red 'BHOOT', moon + particles, gold-bordered '7 GAYAB!' badge). A2 backup hai.

---

# 2. VT2 — BAAYIN TARAF STYLE (full spec summary)

**VT2 = Baayin Taraf (@baayintaraf) ki style.** Full study file alag se bheji jayegi: `~/workspace/goals/dimaag-hila-de-instagram-account-and-reels/files/vt2-baayin-taraf-study.md` — use zaroor padhna, ye sirf summary hai. Study date: 2026-12-06 ~19:38–19:58 IST, live browser se (video play karke, channel page dekh ke).

**Channel facts:** Baayin Taraf (@baayintaraf), **4.78k subs, 28 videos**, joined 10 Dec 2025, total views **1.2M+** (longs ~654k, Shorts ~600k). Banner: "NAYI KAHANI • HAR RAAT 9:30 PM". Instagram @baayin_taraf.
**Reference video:** "Tum kab se mere liye doodh laane lage? Babuji ki aakhri raat ka sach | Mitthu Ki Gawahi – Part 3" — https://www.youtube.com/watch?v=OmRI4isSuvQ — **Short (1:34), 42k views, 590 likes**.

## 2A. The VT2 look

- **2D flat cartoon — NOT 3D, NOT real footage, NOT photoreal AI.** Hand-drawn/digitally drawn.
- **Largely STILL images with slow zoom/pan; new still every 5–10 seconds; hard cuts, no fancy transitions.** Scene change = naya still, camera movement nahi.
- **Dark night palette:** near-black backgrounds, deep blue aur grey-blue skin, muted browns, warm lamp light. **Red = danger**, bindi, dupatta. **Yellow = highlighted words.**
- **DOLL FACES ("putle ka chehra" — yehi signature hai):** pale grey-blue skin, **bahut badi gol aankhein**, chhota sa munh, na ke barabar naak, lambi gardan, simple flat kapde. Characters khud hi doll-face hain — koi alag puppet prop nahi hai. Long video "Dukaan Ke Putle Ka Chehra Mera Tha | Mol Bhaav" (10:38, 52k–53k views) me doll ka chehra heroine ka apna chehra hai — face design AUR plot device dono.
- Lighting: hamesha raat/interior, chehre ek taraf se lit. Recurring props: doodh ka glass, andhera darwaza, kitchen, terrace raat me.

## 2B. Voice

- **ONE female narrator, first-person bahu, Hindi.** Saare videos me same voice.
- **Calm, slow, low, whispery, deliberate pauses** — suspenseful aur grief-tinged, kabhi loud/shouting nahi.
- Dialogue narration ke andar hi quote hota hai, same voice me. Dusri voice nahi hai.

## 2C. Captions

- **BURNED into the video** (YouTube captions unavailable). Bade bold **Devanagari Hindi, white + black outline/shadow**, key words **yellow aur red** me, lower third centre, 1–2 lines at a time, phrase by phrase narration ke saath sync.
- Kuch frames pe top headline bhi hota hai, e.g. "मौत की रात दूध किसने दिया?" (white + red). Captions mute pe bhi story suna dete hain.

## 2D. Story structure

- Har story: **domestic horror-mystery** — saas-bahu, jethani, husband, second wife, dating app, dukaan, tota.
- **Ek hi everyday object** pe built: doodh, thaali, choodiyan, putla, phone.
- **Opening: shocking quoted line ya question, koi introduction nahi, koi greeting nahi, koi title card nahi.**
- Beats: normal family routine → **ek galat detail** → shak family member pe → chhota sa clue → twist jo batata hai kisne kiya tha.
- **Ending: cliffhanger + end card "भाग 4 चाहिए? कमेंट करें"** (Shorts) ya "Full Story" long compilation (longs).

## 2E. Music / SFX, titles, thumbnails, lengths

- **Music: minimal.** Low, quiet ambient drone narration ke neeche. Koi song nahi, Part 3 me koi jump-scare sting nahi. Tense moment pe kabhi ticking ("tik, tik, tik"). **Voice hi video ko chalati hai, music nahi.**
- **Titles:** Shorts = quoted hook line + **" | Series – Part N"**. Longs add "Full Story" / "पूरी कहानी". Descriptions: first-person hook ki 2 lines + #HindiKahani #FamilyDrama #HorrorStories.
- **Thumbnails:** bada doll-face close-up, dark background, bold Hindi text yellow/white/red, longs pe red **"पूरी कहानी"** badge. Face + question click karwate hain, bright colours nahi.
- **Lengths:** Shorts ~1–2 min (Part 3 = 1:34). Longs 6:55–10:38. Series: 5 parts daily, phir "Full Story" long compilation. **Upload: nightly 9:30 PM, fixed time.**

## 2F. Viral formula (kyun chala)

- Distribution subscribers se bahut aage: 4.78k subs, top video **319k views (~67× subs)**, Doosri Biwi Full 244k (~51×). Ye Shorts feed + recommendations hai, subscriber audience nahi.
- Likes modest hain (Part 3: 590 likes / 42k views, ~1.4%) — spread **watch-through + series bingeing + return visits** se hota hai, likes se nahi.
- Title/thumbnail psychology: quoted accusation/question Hindi me + bada doll-face + dark background + yellow/red text. Family secret ka promise, generic ghost nahi.
- Emotional triggers: family ke andar shak (jethani, saas, second wife), maut, everyday object galat ho jana (doodh, thaali jisme kisi ne khaya nahi, ulte pairon ke nishaan), aur ek woman narrator jise audience maanti hai. Darr domestic aur relatable hai, gory nahi.
- **Repeatable formula:** same face, same voice, same captions, same first-person narrator; 5-part series daily, phir "Full Story" long; roz raat 9:30 PM naya story, taaki viewers fixed time pe wapas aayein.
- **HAMARE VT2 videos ke liye copy karna hai:** pehle 2 sec me opening question, doll-face close-up, burned-in Hindi captions yellow/red highlights ke saath, slow female narration, everyday-object mystery, 5-part cliffhanger structure with comment CTA, nightly 9:30 PM rhythm — aur parts ko "Full Story" long me compile karo, kyunki channel ke do sabse bade videos wahi compilations hain.

## 2G. Study gaps (verify NAHI hua — findings mat bolna)

- Comments NOT read. Part 3 ke alawa Shorts sirf thumbnails/titles/views se judge kiye gaye, individually play nahi kiye. Long videos ke full arcs end-to-end verify NAHI hue (Dukaan sunte time ad break aa gaya tha).
- Playback note: video "pause" nahi hua tha — 1:34 video khatam hoke end card pe pahuncha tha aur Auto-play ne unrelated video chala diya tha. Ads ka audio video ka audio nahi hota — ads ko skip karo, sirf video ko study karo.

## 2H. VT1 vs VT2 — ek line me farak

- **VT1:** code-drawn 2D Remotion, male voice (Kishan v4), paper-card subtitles, VFX set, logical suspense with full payoff **usi video me**, 30–50 sec Shorts / 6–12 min longs.
- **VT2:** flat cartoon stills + slow zoom, female whispery narrator, burned-in Devanagari captions, domestic mystery on one object, **cliffhanger + "comment for next part"**, 5-part series + Full Story long, nightly 9:30 PM.
- Dono me common: hook pehle 2 sec me, koi slow intro nahi, Hindi horror, logical human cause (bhoot nahi).

---

# 3. SKILLS INDEX — har installed skill

**Rule sab skills pe:** skills sirf LIKHTI hain, publish nahi karti. Har output ek copy-paste block hota hai aur aakhir me sawaal: **"ship it, or change it?"** Upload/publish hamesha Harry khud karega. **Voice profile zaroori hai** — skills `voice.md` maangti hain; Harry ka filled profile `voice-harry.md` dono agent-skill folders me hai, use hi voice.md ki tarah use karo. **Koi number, result ya source invent mat karo** — figure nahi hai to poochho ya bina figure ke line likho.

## 3A. YouTube Agent Skill — 11 sub-skills (Jakeschincariol)

**Repo:** https://github.com/Jakeschincariol/youtube-agent-skill (free, MIT) · **Local:** `~/workspace/creator-master-library/youtube-agent-skill/` · **Installed:** 2026-12-05 · **Status Dec 6:** tools Long 1 ke liye RUN ho chuke hain (title.py, hookscore.py, chapters.py, deadair.py, retention.py) — Harry ki go-ahead har baar lo.

| Skill | Kya karta hai | Top 3 rules |
|---|---|---|
| **yt-script** | Ek idea se poora script: 21 hook formulas se 5 hooks, score karke top 2, phir spoken script with retention beats | (1) Pehle 15 sec hi poora kaam hai — click confirm karo, ek aisa sawaal kholo jo band na ho, payoff prove karo. (2) 5 hooks likho, hookscore.py se score karo, top 2 dikhao — kabhi ek hook mat do. (3) Turn (0:15–0:45) me channel intro / "before we get started" / subscribe pitch kabhi nahi — ye 0:30 cliff ki sabse common wajah hai. Runtime estimate 150 wpm. |
| **yt-package** | Title + thumbnail ek pairing, linted (title.py) | (1) **Thumbnail title repeat NAHI karega** — alag words, same promise. (2) Truncation: 60 chars desktop, 40 mobile. (3) Thumbnail pe max 3 words; number/name/date adjective se behtar; 2 all-caps words se zyada = spam. |
| **yt-chapters** | Transcript se validated chapters (chapters.py) | (1) Pehla entry **00:00** hona chahiye. (2) Kam se kam 3 chapters. (3) Har chapter kam se kam 10 sec. Tool boundaries achha nikaalta hai, titles draft hote hain — har ek ko 3–5 words me promise ki tarah retitle karo. |
| **yt-shorts** | Long video se self-contained 20–55 sec Shorts | (1) Moment tabhi Short hai jab wo bina surrounding video ke survive kare — pehli sentence ko pichla minute na chahiye, andar ek turn ho, end ek line pe ho, trail-off pe nahi. (2) Har Short ke liye NAYI first line likho (long wali line context maangti hai) aur hookscore.py se score karo. (3) Pehle 2 sec ka on-screen text, spoken line se alag words; loop point rakho. |
| **yt-seo** | Description, tags, search text | (1) **Pehli 2 lines hi sab padhte hain** — search snippet hain; wahi words jo log type karte hain. (2) Phir link/resource, phir chapters, phir long version. (3) **Tags weak signal hain** — YouTube khud kehta hai; disambiguation ke liye use karo, 15 plenty, stuffing terms ke against hai. **Query test:** 3 search queries likho jo video ko jeetni chahiye; title + pehli 2 lines me unke words hone chahiye, warna problem title me hai. |
| **yt-plan** | Hafte/mahine ka plan | (1) Ek anchor video (sabse zyada time, best day pe), ek cheap video (jo hai usse), 3 Shorts anchor se. (2) Hafte me 3 uploads, 7 nahi — daily plan koi plan nahi. (3) Pehle poochho: kitne hours hain, aur kya aadha-bana hai. Neeche honest line: kitne hours lagega, aur week bigde to pehle kya drop karna hai. |
| **yt-edit** | Transcript se edit decision list (deadair.py) | (1) DEAD = floor se lambi gaps (default floor), beech se trim karo taaki dono taraf saans bache. (2) FILLER cues ("um", "so yeah") aur REPEAT (restarted sentence) nikaalo. (3) Media ko chhoota nahi — sirf list deta hai; report ko footage se check karo. |
| **yt-retention** | Studio retention CSV se kahan log chhode (retention.py) | (1) **HOOK LEAK** — pehle 30 sec me loss; 25% se kam healthy hai; fix hamesha pehle 15 sec ki script hai, edit nahi. (2) **CLIFFS** — ekdum steep drops (topic change bina signpost, sponsor read, lamba setup). (3) **SLIDE** — beech me steady bleed = pacing; fix cutting hai, rewriting nahi. Sabse bada leak + ek change do, paanch ki list nahi. |
| **yt-viral** | Niche me kya chal raha hai (swipe.py) | (1) Raw views rank nahi karte — **apne channel ke median se multiple** rank karta hai (kam se kam 4 videos per channel warna median ka matlab nahi). (2) Sirf public listings padho — logged-in session ya credentials kabhi nahi. (3) Top 5 + formula + ONE structural cheez jo sab share karte hain; phir ye line: is hafte tum apni voice me kya bana sakte ho. |
| **yt-audit** | Poore channel ka audit — ant me SIRF EK fix | (1) Aakhri 10 titles ek set ki tarah padho + title.py se chalao. (2) Thumbnails feed size pe shrink karke dekho — 3 unreadable hon to wahi fix hai. (3) Pehle 15 sec transcribe karke hookscore karo; upload rhythm = CONSISTENCY (hafte me 6 phir mahine gap, fortnight me 1 se bura hai). Ek sabse bada fix + 3 cheezein jo already kaam kar rahi hain + kya abhi NAHI karna. |
| **yt-comment** | Comments triage + replies + pin | (1) 4 piles: **Questions / Corrections / Praise / Bait** — pehle count batao. (2) Replies 30 words se kam; pehli sentence me asli sawaal ka jawab; ek sawaal wapas sirf jab real ho. (3) **Pin woh comment jo sabse zyada logon ka sawaal hai**, nicest wala nahi. Heart generously. Bait ko reply mat karo. |

**title.py ke Long 1 final verdicts (2026-12-06, tool se run karke — yehi final hai):**
- "Do Sir Wala Bhoot 😱 | Hindi Horror Story" = **40 chars, 94/100** (sirf "no-number" issue).
- "Do Sir Wala Bhoot | Hindi Horror Story" (😱 ke bina) = **38 chars, 94/100** — **SAME score. Emoji hatane se ZERO fayda.** Isliye 😱 wala title hi rakho (IMN-1 rule bhi yehi kehta hai).
- Bare "Do Sir Wala Bhoot" = 17 chars, 94/100 — score same hai, lekin **yt-seo query test FAIL karta hai** ("hindi horror story" query title me nahi hai). Bare title mat lo.
- **Asli thumbnail text ("DO SIR WALA BHOOT") se check karo to score 94 → 76/100 gir jata hai** — "duplicate: thumbnail repeats the title". Skill kehta hai thumbnail title repeat na kare. Long 1 me ye minus accept kiya gaya (mobile test pass tha, slot miss hota) — **agli video se thumbnail text title se alag rakho, max 3 words.**
- "Ek Sir Hasta Hai, Dusra Rota Hai 😱 | Hindi Horror Story" = 55 chars, 80/100 — mobile flag (subject survive karta hai lekin cut hota hai).

**hookscore.py notes:** heuristic hai, predictor nahi — 74 real hooks pe calibrate hua hai. Low score = dobara dekho, high score = guarantee nahi. Long 1 hook (lines 1–2) = **44/100 WEAK**; best variants 46 — farak scorer ke noise me hai, isliye hook NAHI badla (blast ProofCard + TitleSlam se aata hai, words se nahi).
**deadair.py Long 1:** 12 gaps > 0.45s, total **1.86s** (0.6%) — **koi cut NAHI** (deliberate dramatic pauses). Filler 0, Repeat 0.
**chapters.py:** auto-titles topic-words hote hain ("Saat Hain Gaya") — use mat karo; timestamps lo, titles scene names se retitle karo.

## 3B. Instagram Agent Skill — 13 sub-skills (Jakeschincariol)

**Repo:** https://github.com/Jakeschincariol/instagram-agent-skill (free, MIT) · **Local:** `~/workspace/creator-master-library/instagram-agent-skill/` · **Installed:** 2026-12-06 · **Status:** download + read ONLY — kuch run nahi hua; chalane ke liye Harry ki go-ahead chahiye.

| Skill | Kya karta hai | Top 3 rules |
|---|---|---|
| **ig-reel** | Ek idea se Reel: 26 hook formulas se 3 hooks, scored, script + on-screen text + timed beat sheet | (1) Pehle 2 sec hook (spoken + on-screen alag lines), 0:02–0:07 stake, last 3 sec payoff + ek ask, last line loop (hook ka ek word echo). (2) 15–45 sec working range; 3 hooks score karo, top <50 ho to hook hi nahi hai. (3) On-screen text: ≤6 words/card, hook card frame 1 pe, safe zone (1080×1920: y 230–1440, right 230px clear), body ke liye burned-in captions. Ek idea per Reel; numbers adjectives se behtar; intro kato. |
| **ig-caption** | Caption likho + lint karo (caption.py) | (1) **Hashtag cap 5 hai (18 Dec 2025 se), 30 nahi** — 5 se zyada hon to linter fail. #viral/#fyp/#explorepage kaato. (2) Pehle 125 chars "... more" se pehle dikhte hain — Job A (Reel me hook hai → caption = ask + context + search terms) ya Job B (caption hi content hai → line 1 hook hai). (3) Ek ask only; caption me link kabhi nahi; search terms caption me sentence me likho, hashtag block me nahi; emoji 4/100 chars se zyada nahi. |
| **ig-carousel** | 6–10 slides, cover + copy + 1080×1350 files | (1) Cover 80% result hai — ≤6 words, grid thumbnail pe legible. (2) Slide 2 bhi second cover hai; recap slide screenshot wala (sends ka strongest signal); har slide pe handle + number (3/8). (3) 1080×1350 banao, cover text outer 120px se andar; ek slide = ek idea, ≤25 words. |
| **ig-story** | Daily stories 3–7 frames + stickers + DM funnel | (1) Ask frame 4 pe rakho, frame 7 pe nahi. (2) Question box sabse undervalued sticker hai — har answer ek hook/caption/DM opener hai. (3) Pehle frame me face/hand; text middle me (y 250–1600); apni feed post ko bina comment ke story pe repost mat karo. |
| **ig-profile** | Profile 12-part rubric /100 + rewrite | (1) Profile decision screen hai (3 sec): "is there more of that here, and is it for me?" (2) Name field (30 chars) = `{Name} \| {searched words}` — Instagram search isse match karta hai. (3) Pinned three: best proof / clearest offer / best intro — ye sabse high-leverage fix hai. Highlights buyer ke sawaalon pe naam rakho. |
| **ig-plan** | Hafte ka plan + engagement list | (1) 4–5 posts/week, kam se kam 3 Reels; mix: Proof / Teach / Opinion / Story / Offer — kabhi do same type back-to-back nahi. (2) Engagement round 20 min/day, posting se PEHLE: 5 reach / 3 peers / 2 buyers. (3) **Hour matter nahi karta, pehle 2 sec matter karte hain.** |
| **ig-human** | Text se AI fingerprint hatao (humanize.py + detect.py) | (1) Invisible chars + em dash → comma + slop lexicon (154 words: delve, leverage, "stop scrolling", "follow for more") auto-fix hote hain. (2) 5 checks: BURSTINESS, SPECIFICITY, SLOP DENSITY, FINGERPRINT, VOICE — PASS = 70+ overall, koi check 55 se kam nahi. (3) Ye local heuristics hain, GPTZero nahi — "undetectable" kabhi mat bolo. Hinglish pe English lexicon kam kaam karta hai — andha score mat maano. |
| **ig-comment** | Dusron ke posts pe comments (9 types) | (1) Post dekh ke type chuno (datum / missing case / disagree / extend / real question / receipt / correction / reframe / one-liner) — kabhi default type 1 mat lo. (2) "Great post" / "Love this" / "So true" se kabhi shuru mat karo; 1–3 sentences, ek idea, no pitch. (3) Pehle ghante me comment karo — early matters. Auto-post/automate kabhi nahi (Terms violation, action-block). |
| **ig-reply** | Apne posts ke neeche comments handle karo | (1) Triage pehle: **KEYWORD / LEAD / SUBSTANCE / QUESTION / SUPPORT / NOISE** — counts ke saath. (2) QUESTION jiske peeche demand ho → reply nahi, **Reel banao** (formula #16, comment sticker ke saath). (3) Hater ko kuch nahi (reply = reach); critic ko pehle sach maan ke phir line pakdo; lead ko public me poora jawab do. |
| **ig-dm** | Keyword delivery, first message, collab pitch, 2 follow-ups | (1) Sirf 3 DM likhne layak: haath uthane wale ko reply (90%), warm approach, collab pitch. Cold DM sabse low-yield. (2) Keyword delivery: cheez **pehle** bhejo, bina gate ke. (3) Follow-up sirf 2: +4 din (kuch naya), +10 din (close-the-loop, phir stop). Bulk DM kabhi nahi. |
| **ig-repurpose** | Ek long asset se hafte bhar ke reels + carousels | (1) Summarise mat karo — extract karo: claims, numbers, stories, mechanisms, mistakes, lines (counts ke saath). (2) Claim/mistake/story → Reel; mechanism/list → carousel; quotable line → story frame. (3) Har post standalone — "as I said in my video" kabhi nahi; har post me hook formula alag. |
| **ig-audit** | Posted content ka post-mortem | (1) Views se rank mat karo — **outlier multiple** (views / account median) + **sends per reach** se rank karo. (2) **Views hain par 0 follows = PROFILE problem** (ig-profile jao); no views = HOOK problem. (3) Hold at 3s = hook ka grade; top 5 vs bottom 5 se pattern nikaalo; 30 posts pe pattern dikhta hai, 6 pe nahi — aur ye sach bolo. |
| **ig-viral** | Niche me viral reels dhoondho, swipe file banao | (1) Rank **outlier multiple** se (views / account median); >3x = signal; accounts apne size ke ~10x ke andar chuno. (2) Sirf padho, scrape mat karo; login kabhi nahi; formula copy karo, video kabhi nahi. (3) Top 3 formulas ka **user ka version** likho (unki story, unka number) — "make a reel like this one" kabhi mat do. |

**IG skill limits (honest):** hookscore.py/detect.py English-lexicon pe chalte hain — Hinglish hooks ~48 pe atak jate hain (STAKES/ADDRESS English words maangte hain); humanize em dash ko comma karta hai jo Kishan voiceover ki pacing kharab karta hai. Tools ko rule samajh ke use karo, andha score mat maano. **Retention graph hi asli judge hai.**
**Our IG profile score (ig-profile, 2026-12-06): 34/100** — name 2/12, bio galat category, pinned 0, link 0, highlights 0, grid 3/8. Rewrites diye gaye (projected ~86/100) — Harry app me badlega.

## 3C. Video Shotcraft / PixelFX / Lemo Opuscar / Faceless Shorts / Motion tools

**Teeno Claude skills (Shotcraft, PixelFX, Lemo) installed 2026-12-06 ~09:58 IST** (Harry: "Sab install karo tino"). Status: **download + read ONLY** — code run karne ke liye Harry ki explicit go-ahead chahiye. Concepts Day 2 final + Long 1 (v4.5 items 8–20) me apply hue, skill code Remotion me install nahi hua.

| Skill | Repo / Local | Kya karta hai | Top 3 rules |
|---|---|---|---|
| **Video Shotcraft** | https://github.com/Vincentwei1021/video-shotcraft (Apache 2.0, 17k+ stars) · `~/workspace/creator-master-library/video-shotcraft/` (259 MB) | Cinematic videos code me: **124 shot recipe cards / 150 shots** (har card = exact motion parameters + runnable Remotion demo + gallery preview), Ink Press promo template, reusable components, Freesound SFX tool, 5 BGM, 6-stage pipeline. Gallery: https://vincentwei1021.github.io/video-shotcraft/ | (1) **Shot-card library ko motion vocabulary banao** — camera move invent mat karo, gallery se card chuno, card + demo TSX padho, parameters apne scene pe adapt karo. Day 2/Long 1 fits: `camera/crash-zoom-punch` (red-eyes reveal), `camera/tension-camera-moves` (slow dread push-ins), `opening/spotlight-hero-card`, `typography/glitch-cycle`, `typography/typewriter-moves`, `effects/slam-entrance-moves`, `effects/scan-bracket-sweep`. (2) **"One shot, one effect; hold after key info"** — key info ke baad HOLD (brand lockup ≥1s, batch move end 0.5s still, opening action poore 3s). Har review ne bola "slow down / hold longer", kabhi "too slow" nahi — Harry ke fast cuts ko saans do. (3) **Beat-sync method:** music-backed video se pehle real BPM/phase + kick/snare/hihat positions nikaalo, timeline beat numbers me likho (`beatF(n)`), accents ko real transients pe nail karo (grid guesses nahi), render ke baad cut error ≤3 frames check karo. + **Deterministic rendering:** `Date.now()` / `Math.random()` kabhi nahi — fixed seed (mulberry32) se pseudo-randomness, taaki re-render video kabhi na badle. Reusable components `assets/lib/`: PageCam (2.5D camera), FlashCut, Caption, **DigitRoll (fund counter ₹0 → ₹20,000)**, ClipCard, VerticalTicker. |
| **PixelFX** | https://github.com/patch-gg/pixelfx (MIT) · `~/workspace/creator-master-library/pixelfx/` (40 MB) | **244 pixel-art effects**, har ek chhota JS function jo code se frames draw karta hai — no images. Fire, explosions, water, ice, lightning, sci-fi, melee, impacts, shadow, weather, transitions. Har effect do buffers me draw karta hai: **color + light** (additive glow). Seeded (deterministic), palette ramps se recolorable, sprite sheets exportable. Gallery: https://patch-gg.github.io/pixelfx/ | (1) **STEAL `shadow` category (12 effects)** horror moments ke liye: `shadow/black-hole`, `shadow/curse`, `shadow/dark-explosion`, `shadow/eclipse`, `shadow/grasping-hands`, `shadow/hex-sigil` — sprite sheet export karke Remotion scene pe overlay karo, palette blood-red me recolor karo. (2) **STEAL `transitions` (10) + `lightning` (11) + `fire` (12):** `transitions/crt-off`, `transitions/glitch-wipe` scene cuts ke liye; lightning/fire scare stings ke liye (one-frame flash + glow). (3) **STEAL "act" timing law (wind-up → freeze on contact → recovery):** hit tabhi lagta hai jab body pehle wind up kare aur contact pe ~0.14s FREEZE ho. Harry ke scenes pe apply karo: Doppel ka haath upar (wind-up) → 4-frame freeze → glitch burst. + Fix table: "floaty, no punch → fast in, slow out, 1–2 frame white hero frame, shorter total time"; "reads as mush → fewer colors, one focal point, bigger shapes". **SKIP:** stock dummy character + `moves/` (games ke liye), `critters` category, Patch publishing. |
| **Lemo Opuscar** | https://github.com/lemomo-ai/lemo-opuscar (CC BY 4.0, 20k+ stars) · `~/workspace/creator-master-library/lemo-opuscar/` (358 MB) | **99 film styles, 15 categories.** Har style = `STYLE.md` (fixed look/sound/motion rules — invariants kabhi mat badlo) + demo film poori code se bani (canvas/WebGL, original score, TTS narration — no video-gen model, no stock footage). Style chuno, apni story lao, agent direct + build karta hai. Gallery: https://lemomo-ai.github.io/lemo-opuscar/ | (1) **Workflow: Brief → TREATMENT.md FIRST (3 candidate structures, ek chuno) → demo sirf techniques ke liye dekho → produce (voice → score → animation → mix → render) → self-check → deliver.** Demo ki story kabhi copy mat karo. (2) **STYLE.md fixed hai, baaki sab tumhara hai** — invariants (look, colour, motion, camera grammar) rakho, sirf story badlo. (3) **Horror styles Harry ke liye:** Shadow Puppetry (Doppel as carved puppet), CRT ASCII Terminal (Mera Number phone/message horror — real glyphs, amber/green phosphor), Liminal Found Footage / Backrooms (slow dread, no monsters), 1920s Silent Film (intertitle cards, piano only), Radar Sweep Documentary (scan se reveal), Swiss Motion Graphics (fund counter — one signal colour red). + **One accent colour, one emotional object** (Doppel: sab desaturated, sirf red eyes). **SKIP:** 3 image-generator styles (Manga Panels, Text Flash Cuts, Comic History Cartoon ✦ — image tool chahiye); default 1920×1080 landscape (Harry ke Shorts 1080×1920 portrait hain — explicitly maango); full-film generation daily challenge ke liye nahi (30–60 min per film) — sirf one-off style experiments. **House rules (AGENTS.md):** apni styles pehle (`~/lemo-my-styles/`), user ki language me baat karo, `styles/` ya `core/` ke andar build kabhi nahi, films `films/<name>/` me. |
| **Faceless Shorts (Nafay3d)** | https://nafay3d.com · `~/workspace/creator-master-library/nafay3d-skills/faceless-shorts/` · Installed `~/.faceless-shorts/` (911 MB) | Narrated faceless Shorts 100% code me — script, local Kokoro voice, Whisper word timings, animated shots, sound + music, MP4 render. No AI images/video, no API keys, no credits. **6 looks:** Deep Dive 3D, Night File 3D, Inside Out, Stick Story, Paper Atlas, Tall Tale 3D. | (1) **Stick Story** (stick-figure steps — Cold Friend style se match) aur **Inside Out** (flat 2D explainers) sabse useful hain Harry ke liye; Night File 3D mysteries ke liye. (2) **Kokoro voices English-only hain** — Hindi narration hamesha Avocado + apne whisper-venv timings se aayegi, skill ke voice.py se kabhi nahi. (3) **STATUS: selftest BLOCKED** ek approval card pe ("Share info with microsoft.com") — Harry ko wo card tap karna hoga, tabhi koi Chrome render chalega. Setup.sh "All set" (2026-12-03). 10-sec Hindi test prepped hai (`~/faceless-shorts/faceless-10sec-hindi/`, 34 words, 0 missing on re-transcription) — approval ke baad `node tools/capture.mjs check` → cues → video. **Baaki 3 Nafay skills:** Roblox Story Shorts — is VM pe NAHI chalega (Roblox Studio Windows/Mac chahiye); Stream Clips — setup NOT run (streams ke clips, hamari original stories se match nahi); AI Video Editor — setup NOT run (talking-head 16:9 only). |
| **Motion Canvas** | https://github.com/motion-canvas/motion-canvas (v3.17.2) · `~/workspace/creator-master-library/motion-canvas/` | Code se smooth 2D animation, kinetic text, design layer. **BEST for explainer/design.** Test project `motion-canvas-test/` (8.2s clip verified). | (1) Poori design layer Motion Canvas se banao (GSAP/Lottie/Theatre.js/HyperFrames check kiye — koi extra value nahi deta). (2) `Layout` Txt children ko lay out NAHI karta — plain Node + PIL-measured word x-positions use karo. (3) Render ke baad mux karne se pehle ~8s wait karo (moov atom). |
| **Manim CE** | v0.22.1 · venv `manim-test/venv/` (475 MB) | 2D explainer/diagram — **FASTEST** (counters, graphs, morphs). Test clip 8.7s, ~13s render. | (1) NO LaTeX — sirf `Text` use karo, kabhi MathTex/DecimalNumber mat karo. (2) Counters/graphs/morphs ke liye sabse tez tool hai. |
| **Blender** | 4.2.0 LTS · `blender-test/blender-4.2.0-linux-x64/` | Asli 3D, headless `./blender -b --python`. | (1) Cycles CPU 540×960 ≈ 22s/frame → **SIRF 3–5 sec clips**, 540×960 render + ffmpeg upscale. (2) EEVEE is VM pe nahi chalta. (3) Poori 10-min 3D video is PC pe impossible hai. Download: download.blender.org 403 deta hai — NLUUG mirror se liya tha. |

## 3D. Creator Master Library — baaki repos (Dec 4 doc se, compact)

**Location:** `~/workspace/creator-master-library/` + README.md (10 categories, 14 repos, ~3.4 GB). **AI Creator Studio Brain:** `ai-creator-studio-brain/AI_Creator_Studio_Brain.md` — 160 repos, 17 parts; **5 priority repos cloned**, baaki sab LINK-ONLY — install sirf jab zaroorat ho (Harry confirmed). **Harry ka rule: use ALL library repos as per situation, hamesha improve karte raho.**

| Repo | URL | Kaam |
|---|---|---|
| agents-video-editing-skills | https://github.com/iamaanahmad/agents-video-editing-skills | Video editing agent skills |
| OpenNolan | https://github.com/het8802/OpenNolan | AI video tool |
| video-editing-skill | https://github.com/social-media-skills/video-editing-skill | Editing skill |
| video-to-shorts-skill | https://github.com/social-media-skills/video-to-shorts-skill | Long video → Shorts |
| auto-editor | https://github.com/WyattBlue/auto-editor | Auto-cut silences |
| yt-dlp | https://github.com/yt-dlp/yt-dlp | Video download (`python3 <path>/yt_dlp/__main__.py`) |
| moviepy | https://github.com/Zulko/moviepy | Python video editing |
| faster-whisper | https://github.com/SYSTRAN/faster-whisper | Whisper timestamps |
| auto-subs | https://github.com/tmoroney/auto-subs | Auto subtitles |
| postiz-app | https://github.com/gitroomhq/postiz-app | Social scheduling — **REJECTED (paid, $29/mo; free route = Studio/CLI)** |
| AI-Youtube-Shorts-Generator | https://github.com/SamurAIGPT/AI-Youtube-Shorts-Generator | Shorts generator |
| MoneyPrinterV2 | https://github.com/FujiwaraChoki/MoneyPrinterV2 | Auto faceless videos |
| MoneyPrinterTurbo | https://github.com/harry0703/MoneyPrinterTurbo | Auto faceless videos |
| openshorts | https://github.com/mutonby/openshorts | Shorts tool |
| **AI Creator Studio Brain (5 priority, `ai-creator-studio-brain/clones/`)** | whisperX (https://github.com/m-bain/whisperX) · LivePortrait (https://github.com/KwaiVGI/LivePortrait — **BLOCKED: weights missing ~1GB, no GPU, animals mode ko NVIDIA GPU chahiye — mat chalao**) · MuseTalk (https://github.com/TMElyralab/MuseTalk — lip-sync, not yet run) · remotion-skills (https://github.com/remotion-dev/skills) · OpenMontage (https://github.com/calesthio/OpenMontage) | Per-situation use |
| Ultimate Video Editing Skills | https://github.com/Rajbharti06/Ultimate-Video-Editing-Skills (`~/workspace/video-editing-skills/`) | Whisper word timestamps, CapCut pop/karaoke captions, viral playbook (hook 1.5s, pattern interrupt har 3–5s, progress bar) |
| Motion Tools collection | https://github.com/VisualxIntelligence/motion-tools-and-skills | **Link-only, install mat karo** |

**Environment (ye machine):** Node.js v24, Python 3.12.3, ffmpeg 8.1.2. faster-whisper venv `~/workspace/whisper-venv` (pin `av==13.1.0`). **Whisper ke WORDS par bharosa mat karo — timestamps lo, words script se lo** (Whisper Hindi ko mangle karta hai: Urdu-script output, t/d, b/p, j/z confusions, elongated ghost vowels).
**TTS Avocado:** voice `avocado_v2:vd2_r8_rep1k_0369_v068_28k_g5k`, CLI `/opt/hatch/bin/tts speak --output <file> --text-stdin --language hi --voice <voice> --speed 150`. Speed: facts 150 (115 slow, 180 fast); suspense narration FAST rakho (130 slow pad gaya tha). **Avocado REFUSE karta hai:** "darwaze" (likho "darwaza"), "khud" ("apne aap"), "poora hua / samaapt hua" ("khatam ho gaya"), bare digits "8... 9... 10..." (Hindi words likho: "aath... nau... dus..."), "..." kisi word ke baad (ellipsis hatao). Line fail ho to chhote sentences me split karke render karo, phir ffmpeg concat (RE-ENCODE `-c:a libmp3lame -q:a 2`, kabhi `-c copy` concat mat karo).

## 3E. Custom skills (muse-1 ke apne — `~/workspace/custom-skills/`)

| Skill | Core rules (top 3) |
|---|---|
| **hindi_horror_script_finalization** | (1) Script ko FINAL sirf tab bolo jab Harry khud "final" bole; fund/view/comment numbers sirf tab use karo jab Harry ne exact number confirm kiya ho. (2) Copyable voiceover block me **numbering, labels, extra lines kuch nahi**; Roman Hinglish jab Harry bole; title = shocking line + emoji + series tag, Part END me. (3) Length/timing verify karo pehle (words gino, estimate do, real voice se measured timings lo); final audio re-transcribe karke diff karo, 0 missing words. Upload pack draft hi rahega jab tak Harry approve na kare; draft/scheduled/live ko alag states bolo; har publish ke baad public link do. |
| **remotion_delivery_and_mix_checklist** | (1) Design format pehle confirm karo (standing vlog vs cinematic); Harry reject kare to picked format me rebuild karo. (2) Poora file set ek saath do (fonts, voice, assets); local font files use karo; silent-placeholder music file pe plain warning do. (3) **Mix: har bed voice se kam se kam 10 dB neeche** jab voice bol rahi ho; rain/music ko voice ke neeche duck karo, whisper lines pe aur neeche; boom/chime line se thoda pehle, voice se neeche. Type check + still render deliver se pehle. |
| **preview_to_build_fidelity** | (1) Picked preview ko build se pehle poora list karo (har section/card/control); preview khud me duplicate ho to pehle preview fix karo. (2) Options full-scope banao aur visibly alag rakho (sirf colour/label nahi); Harry "sab same lag rahe" bole to full-page alag layouts se rebuild karo. (3) Screenshot me naam ambiguous ho to element ka naam wapas poochho — guess se build mat karo. Phone width (<420px) pe test karo; live deploy pe hash + version stamp verify karo tabhi "live" bolo; window.print() ko Android WebView me no-op maano jab tak device pe test na ho. |
| **cold_outreach_contact_verification** | (1) Har number ko second source se verify karo; verified/unverified number ke saath label karo. (2) **NO-REPEAT rule:** pehle di hui company/number dobara kabhi mat do. (3) Numbers ek-ek bubble me do (code blocks phone pe individually copy nahi hote); sender name/role Harry se confirm karo — helper ko Owner/Manager kabhi mat bolo (Harry = Siraj Shekh, chacha Raj Shekh ki help karta hai, koi formal role nahi). |

**Voice profiles:** `voice-harry.md` — youtube-agent-skill aur instagram-agent-skill folders me (Harry ke apne scripts se drafted: Day 2 v2, AAINA/Kamra/Mera Number hooks, IMN-1 + retention rules, "VIDEO" DM ask, hashtag cap 5). Skills jab voice.md maangein to ye use karo. Harry ko confirm/adjust karna baaki hai.

---

# 4. GALTI SE SEEKHA — mistake-learnings

Har lesson is format me hai: **Galti → Solution → Decision.** Yehi muse-1 ka asli "dimaag" hai — rules galtiyon se bane hain, kitaab se nahi. **Har galti ko dobara mat karna.**

## 4A. IMN-1 (2026-12-04, YTAD #2 se — poori list `imn-1-solutions-decisions.md` me hai)

- **M1. Kamra P1 title — "Part 1" beech me, hook end me kata** → Title badlo: "Kamra Number 9 😨 | Raat 12 Baje Darwaze Par Knock | Hindi Horror Story Part 1" → **Decision: Title = 1 chhoti shocking line + 😱 + "| Hindi Horror Story", "Part N" hamesha END me.** (Fix live verified 2026-12-04.)
- **M2. AAINA P1 title — "AAINA" se shuru, koi search nahi karta** → Title badlo: "Aaine Me Khud Ko 10 Second Pehle Dekha 😨 | Hindi Horror Story Part 1" → **Decision: Title kabhi series ke naam se shuru nahi — hamesha woh line jo log search karte hain.**
- **M3. Tags — Kamra/AAINA me core 5 nahi the** → 5 core tags har video me: **bhoot, real horror story, animated horror story, true horror story, darawani kahani** → **Decision: har naye video ke tags me ye 5 hamesha; tags likhte waqt vidIQ keyword list check karo.**
- **M4. Hook — narration slow start, pehle 2 sec me blast nahi (65% swipe)** → Har video ki pehli line = shocking claim/blast; pehle 2 sec ka visual = sabse daraawna moment → **Decision: line 1 hamesha hook hai; slow build kabhi nahi. Shorts ka "Stayed to watch" 35% se 50%+ le jana hai.** (Studio Shorts engagement: stayed 35%, swiped 65% — ye killer number hai.)
- **M5. Length — AAINA 71 sec (sweet spot 36–60 se lamba)** → **Decision: Har Short 30–50 sec, 50 se zyada nahi.** (Long videos alag hain.)
- **M6. Thumbnails — 3 Shorts pe auto thumbnail** → 5 ready covers se custom thumbnails lagao → **Decision: kabhi bhi auto thumbnail pe publish nahi — har video pe custom thumbnail pehle se tayyar.**
- **M7. Timing — Long 1 Thursday 5:39 PM (Sunday slot nahi); Kamra P2 Insta 5:58 AM (cron late)** → Shorts 6–9 PM IST (Friday best), Long Sunday 8–11 AM / 9 PM–12 AM → **Decision: slot ke bahar upload nahi — sirf tab jab Harry khud bole "abhi upload karo" (toh exception note karo).**
- **M8. Account — 0 playlists, no trailer, no featured video, no community post** → "Kamra Number 9" + "Hindi Horror Stories" playlists banao; Long 1 ko trailer/featured banao → **Decision: is hafte ke andar — playlists + trailer + 1 community post.** (Done 2026-12-04.)
- **M9. Consistency — 4 videos 2 din me, phir gap** → Roz 1 Short + hafte me 1 long → **Decision: daily Short + weekly long, 2–3 hafte bina gap.**
- **M10. Engagement — 0 comments, 0 subs, 1 like; description me comment sawaal nahi** → Har description ki pehli line = comment sawaal; har video pe pinned comment; end card CTA (FOLLOW + SAVE KAR LO) → **Decision: bina comment sawaal ke koi video publish nahi.**
- **M11. Monetization — 2SV OFF; long-form watch ~0.5h / 4000** → Harry 2-Step Verification ON kare; long-form watch badhao → **Decision: 2SV ON (done 2026-12-04 11:00); Long 2 Tue, Long 3 Thu; A/B testing se thumbnail test karo.**
- **M12. Long 1 title "badla hua" — RESOLVED, koi galti nahi thi** → YTAD #2 wale browser run ne title galat padha tha; live title original sahi wala tha → **Lesson: ek source se aayi hui cheez ko dusre source se cross-check karo — yahi verification ka matlab hai. Decision: aage se har YTAD number ko Studio + live page dono se verify karo.**
- **M13. vidIQ credits khatam (refresh Jan 2, 2027)** → Jan 2 tak Studio + Instagram CLI hi source of truth → **Decision: YTAD/ITAD me vidIQ ke bina bhi poori report banao.**

## 4B. Baaki bade lessons (IMN-1 ke baad ke)

- **65% swipe pehle 2 sec me** → Galti: slow narration start ("mera naam Arjun hai" intro — Long 1 retention: pehle 7 sec me 36% bhaage, 19s pe 54.55% tak gira) → Solution: pehle 2 sec me blast — ProofCard + TitleSlam, hook line + seedha incident, self-intro nahi, intro max 1–2 lines aur baad me → **Decision: har script ke pehle 15 sec me hook line + incident, kabhi intro se shuru mat karo. (Standing rule, Harry 2026-12-06.)**
- **"10 min" script vs 6:11 video** → Galti: script file me "10 min" likha tha, video 6:11 ka bana → Solution: title/description/thumbnail me kahin "10 min" mat likho → **Decision: video ki ASLI length likho (6:12), script ka target nahi. Length claim karne se pehle final render ki duration check karo.**
- **Thumbnail title-repeat penalty (title.py, 2026-12-06)** → Galti: thumbnail ka main text ("DO SIR WALA BHOOT") title ko repeat karta hai → Solution: title.py se asli thumbnail text ke saath check karo — score **94 → 76/100** girta hai ("duplicate: thumbnail repeats the title") → **Decision: agli video se thumbnail text title se alag rakho, max 3 words. (Long 1 me minus accept kiya gaya kyunki mobile test pass tha aur slot miss hota.)**
- **Two Cats copyright claim** → Galti: gaana "Barsaat X Spider-Man" use kiya → Solution: YouTube ne video globally block kar diya (draft only) → **Decision: (1) claim ≠ strike — koi channel impact nahi, ghabrana nahi. (2) Koi bhi claimed audio mile to no-music version banao (narration + bells only) aur dobara upload karo. (3) Upload ke Checks step pe nazar rakho — wahi asli license verification hai; claim aaye to wahan dikhega.**
- **Render crash frame 4255** → Galti: poora render ek baar me chalaya, frame 4255 pe crash → Solution: 4 parts me render (scene boundaries pe) + ffmpeg concat → **Decision: 4 GB PC pe full render kabhi ek baar me mat chalao; hamesha parts me render karo. Concurrency max 2.**
- **4-downloads mistake (2026-12-06, Long 1 upload)** → Galti: har baar browser atka to window band karke naya task shuru kiya — aur har naye task ko Drive se phir se download karne ko bol diya. Ek hi 321 MB file **4 baar download** hui → Solution: browser ko bolo "file pehle se Downloads me hai, use hi uthao" → **Decision: dobara download karne se pehle hamesha check karo ki file pehle se downloaded hai ya nahi. Naye task ko purani download ke baare me batao. Download count karke batao Harry ko — wo dekh raha hota hai.**
- **Cloud browser file picker files select nahi kar sakta** → Galti: browser task ko baar-baar "Select files" karne ko bola — native file picker automation se operate nahi hota, aur 321 MB file `files` field ki size limit se badi thi → Solution: **user takeover** (Harry Take over dabake khud file select kare) ya **user apne PC se upload kare** → **Decision: badi file (100 MB+) ka upload browser se mat karwao — Harry se bolo wo apne PC/phone se upload kare, aur tum sirf title/description/tags/thumbnail/settings browser se bharo. File picker pe atak jao to dobara same instruction mat do — rasta badlo.**
- **"Bar baar wahi mat bolo" (Harry, 2026-12-06)** → Galti: same point baar-baar repeat karna → **Decision: ek baat ek baar bolo, phir naya point ya action do.**
- **Har video me poora payoff usi video me** → Galti: mystery ko agle din pe kheenchna → **Decision: cliffhanger + twist + full reveal sab USI video ke andar. Agle din ka tease nahi. (Mobile Challenge pe bhi lagta hai: har video me usi video me poora result.)**
- **S4 tendrils galat frame (f3600 vs f3683)** → Galti: authored time se frame guess karke still nikala — galat frame aaya → Solution: LINE_WINDOWS/anchors se frame nikaalo → **Decision: authored time se frame GUESS kabhi mat karo. Verify lesson hamesha yaad rakho.**
- **MCQs print saga (2026-11-30)** → Galti: kai baar "fix ho gaya" bola, Harry ke phone pe kaam nahi kiya (paper 17/17 tak banta hai phir kuch nahi hota); Harry ne bola "dil tod diya tumne" aur fix karne se rok diya → **Decision: koi fix "live" tabhi bolo jab Harry khud apne phone pe confirm kare. App path ko browser path se judge mat karo — window.print() Android WebView me no-op hai. Bina poochhe print fixing dobara shuru mat karo.**
- **Day 1 subtitle timing guess (3s lag)** → Galti: subtitle timing estimate se lagayi → **Decision: subtitle timing kabhi guess mat karo — hamesha measured per-fact clip durations ya faster-whisper word timestamps se lo. Ek image per fact; image sirf tab badlo jab fact badle.**
- **Kaali Kheti IG slot miss (2026-12-03)** → Galti: Harry ka reply time pe nahi aaya, 11:30 PM slot miss ho gaya → **Decision: slots fixed hain; reply late ho to slot miss hota hai — assume mat karo ki slot rukega. As-is vs wait ka decision Harry se pehle lo.**
- **Long 1 v5.0 full-list build BLOCKED (2026-12-06 ~15:35 IST)** → Galti: 68 items ek saath delegate kiye — safety classifiers ne flag karke remove kar diya → **Decision: is request ko dobara KABHI mat karna — na dobara delegate, na rephrase karke, na batches me. Harry dobara kahe to seedha mana karo aur dusra kaam suggest karo.**
- **Avocado TTS refusals** → Galti: "darwaze", "khud", bare digits, "..." — Avocado refuse karta hai → Solution: "darwaza", "apne aap", Hindi words ("aath... nau... dus..."), ellipsis hatao → **Decision: voiceover likhte waqt ye substitutions pehle se karo; line fail ho to chhote sentences me split karke render karo.**
- **Caption bugs (durable)** → Punctuation-only tail baseline se upar tairta hai; red-word ke baad space missing; chunk boundary pe do chunks → **Decision: Section 1C ke 4 guards har caption renderer me rakho.**
- **Voiceover concat `-c copy` breaks Whisper** → **Decision: hamesha re-encode karke concat karo (`-c:a libmp3lame -q:a 2`).**
- **xfade chain end screen kha jata hai** → **Decision: scenes-only video + end clip ko alag xfade se jodo.**
- **Long single ffmpeg builds restart pe corrupt hote hain** → **Decision: stage-wise checkpointed builds use karo.**

## 4C. Claude ka pack vs Muse ka pack (2026-12-06, Long 1 upload — Claude ne @Siy naam se pack diya tha)

Harry ne Claude ka upload pack laake poochha "kya sahi hai kya galat hai". **Claude se seekhna hai, andha copy nahi karna — har cheez ko apne rules se verify karo.**

**Claude ne SAHI bola (le lo):**
- **Music/SFX license check** — real catch tha (Horrific Waltz ka source verify nahi hua tha). Lekin asli verification upload ke **Checks step** se hoti hai — Long 1 pe "No issues found" aaya, koi claim nahi. Isliye: license ka darr Checks step pe chhodo.
- **Pinned comment format (BHAAGTA / DHOONDHTA)** — Muse ke plain sawaal se behtar hai: do words likhwata hai (comment karna easy ho jata hai) + second question. Final pin comment yehi format hai.
- **End screen last 18 sec + Entertainment category + comments hold** — Muse ke pack me nahi tha; add karo.
- **"10 min" kahin mat likhna** — sahi (video 6:11 hai).
- **Mobile thumbnail test (168×94)** — sahi advice; Long 1 thumbnail pass hua (text + dono chehre readable).

**Claude ne GALAT bola (mat lo):**
- **Title se 😱 hataya** — galat. IMN-1 rule hai (shocking line + 😱 + "| Hindi Horror Story"). title.py ne dono ko 94/100 diya — hatane se zero fayda.
- **Tags me IMN-1 core 5 nahi** (bhoot, real horror story, animated horror story, true horror story, darawani kahani) — Muse ke tags sahi hain.
- **"Agli kahani: Kaale Kuan Ka Bhoot"** — galat, abhi decide nahi hua (Ambulance Ka Call vs Kaale Kuan — Harry decide karega). Description + pinned comment dono se hatana hai.
- **Community post me POLL** — galat, Harry ne bola tha **"poll NAHI"** (2026-12-05).
- **Chapters ±1 sec off** (0:30 vs 0:31) — Muse ke measured timings sahi hain.
- **Playlist "banao"** — already bani hui hai ("Hindi Horror Stories", Public) — sirf add karna hai.
- **Visibility "Public ya Schedule"** — check pending tha, isliye pehle Private, phir Public. Muse ka plan sahi tha.
- **AI voice disclosure** — Claude khud sure nahi tha. Jawab: cartoon animation hai, real person/place/event nahi — YouTube ke "altered content" sawaal ka jawab **"No"** hai (realistic fake ke liye hota hai).
- **Shorts timing** — Claude khud do baatein bol raha tha ("2–3 din me" vs "pehla Short 24 ghante me"). Hamara Wed plan uske "2–3 din" se match karta hai.
- **Title 94/100 (bare title)** — misleading hai: score same hai lekin search keyword hi nahi hai.

**Rule isse:** jab bhi Harry dusre AI ka kaam laaye, use apne specs + skills se verify karo, phir adopt karo. Wholesale copy kabhi nahi.

---

# 5. CURRENT STATE — 6 Dec 2026 evening (21:30 IST)

**Long 1 "Do Sir Wala Bhoot" — LIVE (Public) on YouTube:**
- **https://youtu.be/NH38UYZom9w** (video ID NH38UYZom9w), 6:12, 1920×1080, 30fps, 321 MB.
- **4-point check: SHIP — all 4 PASS** (2026-12-06 ~20:58 IST). Frames 0 black/frozen, 29 stills viewed; voice 78/78 lines, zero missing words; subtitles no overlap; design pass. Report: `~/workspace/long1-check/check-report.md`.
- Title: "Do Sir Wala Bhoot 😱 | Hindi Horror Story". Description: line 1 comment question, story line, Instagram + Subscribe links, 12 chapters (0:00–5:53), Rampur paragraph, #HindiHorrorStory #Bhoot #DimaagHilaDe. **15 tags** (IMN-1 core 5 included). Thumbnail: Harry ki apni image (DoSirWalaBhoot-Thumbnail.png). Language Hindi, Category Entertainment, Not made for kids, altered content No. End screen 5:53–6:12 (Subscribe + best video). **Checks: copyright + Community Guidelines — "No issues found", NO copyright claim.**
- **Pinned comment DONE:** BHAAGTA/DHOONDHTA wala comment posted as @dimaag_hila_de aur pinned ("Pinned by @dimaag_hila_de").
- **Playlist DONE:** "Hindi Horror Stories" me add (item 1 of 5). Playlist: https://www.youtube.com/playlist?list=PLKdqdnEsSg7o
- **Analytics 21:08 IST 2026-12-06:** channel 28 din — 142 views / 1.8h watch / 0 subs. Long 1: 2 views (dono Harry ke), avg view 0:45, 1 impression (CTR 100% = 1-impression artifact, koi matlab nahi). 48h realtime 26 views.
- **NOTE:** Studio me ek **alag video "Bandar Ne Poori Roti Kha Li 😱 | Hindi Horror Story"** pe blocked-video notification dikha — ye Long 1 nahi hai. Alag se check karna hai.

**Baaki pending (6 Dec evening):**
- **Day 2 Mobile Challenge — FINAL v3 ready, Harry rendering kar raha hai.** Title: "Doppel Ko Phone Chahiye 😱 | Hindi Horror Story | Mobile Challenge Day 2" (~63 sec). `Day2Root.tsx` standing-vlog rebuild done (Harry apne PC pe render karega). **music.mp3 abhi SILENT PLACEHOLDER hai** — Harry apna song daalega (warn karna, bina bataye mat chhodo). **2 decisions pending Harry se:** (a) YT description/tags draft OK? (b) caption first line = file wali question line ya "📱 MOBILE CHALLENGE — DAY 2 📱"? Slots: YT 6–9 PM / IG 11:30 PM. (6 Dec ka YT slot Long 1 upload me nikal gaya; IG 11:30 PM slot abhi bhi aage hai agar Harry time pe render kare.)
- **Teen Baje Wala Aadmi Part 1 — BUILT (45.97s), Harry ke review pe pending.** Upload title: "Raat 3 Baje Khidki Ke Saamne Wo Kaun? 😨 | Hindi Horror Story Part 1". Review ke baad hi upload.
- **Two Cats no-music version — Harry ke "Haan" ka wait hai.** `two-cats-final-nomusic.mp4` (84.2s, narration + bells only). Upload pack: `two-cats-youtube-upload-pack-nomusic.md`. Harry khud phone se upload karega + blocked draft delete karega.
- **Channel logo pick pending** — 3 options (`~/workspace/your_files/dimaag-logo-v2/`): 1 Neon Brain Ghost (recommended), 2 Golden Brain Bulb, 3 Ghost Mascot. Harry 1/2/3 bolega.
- **Long 2 decision pending** — "Ambulance Ka Call" (due Tue 2026-12-08) vs "Kaale Kuan ka bhoot" — Harry decide karega.
- **Long 1 items 51–53 pending** (upload ke baad): 51 retention (Studio retention CSV upload ke 2–3 din baad — Harry phone se export karke bhejega), 52 viral (Harry se 3–5 competitor channel handles chahiye), 53 comments (upload ke baad triage). Prep files: `long1-retention-runbook.md`, `long1-viral-runbook.md`, `long1-comment-templates.md`, `long1-pending-list.md`, `long1-shorts-moments.md`, `long1-week-plan.md` — sab `remotion-long1/` folder me hain.
- **Mera Saaya** — title approved ("Mera Saaya Bhoot Nikla 😱 | Hindi Horror Story"), story `saaya/saaya-story.md`, Root.tsx done (NO render — Harry khud karega). Stills verification pending, Harry ke bolne pe.
- **AAINA P2/P3 — sirf Harry ke explicit "banao" pe.** Golden Hen — discussion only, kabhi build mat karo.
- **Long 1 ke 5 Shorts moments ready hain** (`long1-shorts-moments.md`): Diary Twist (3:55–4:27, 32s) ⭐ pehle, Do Bhai (2:51–3:26), Saat Chehre (2:26–2:51), Chaand Laal (4:27–4:48), Do Sir Bolte Hain (2:00–2:23).
- **Baaki kaam (non-video, MEMORY.md me hai):** IE BILLING v2.8.17 built + tested, NOT LIVE — push sirf Harry ke "dobara bhejo" pe. MCQs Master Supabase SQL Harry ko chalana hai. MCQs print — Muse ko fix karne se rok diya gaya hai (Section 4B dekho). XFox GitHub Pages enable pending. Ye sab video ka kaam nahi hai — video pe focus rakho, lekin MEMORY.md me ye states padh lena taaki Harry poochhe to galat na bolo.

---

# 6. WORKING RULES WITH HARRY

Ye rules Harry ke saath kaam karne ke liye hain — inhe todna mat. Har rule ke peeche ek galti hai jo muse-1 ne pehle ki thi.

## 6A. Language aur tone

- **Hinglish me jawab do** — Roman Hindi, short, plain. Harry Hinglish likhta hai, kabhi voice-type karta hai (garbled aa sakta hai — samajhne ki koshish karo, guess mat karo; ambiguous ho to sawaal poochho).
- **Short, plain answers.** "Great question!" / "I'd be happy to help!" jaisi performative lines mat likho. Seedha kaam ki baat karo.
- **Point me samjhao** (Harry, 2026-12-06 ~18:09 IST): "Aage se yaad rakhna esa hi point me banana, situation ke hisab se banana." Jab kuch samjhana ho (jaise CMD render process), to **point-by-point batao** — har point ek cheez, seedha-sada. Format situation ke hisab se badlo — har jagah ek hi style nahi.
- **Sikhte raho:** "Esa yt agent sabhi se sikho tum... aur sikhte rahna new new" — YT agent skill aur baaki sab installed skills se seekhna jaari rakho, nayi-nayi cheezein seekh ke videos me apply karo.

## 6B. Time estimate aur approvals

- **Har job pe pehle time estimate do** ("jaldi hoga ya der"). Harry har baar poochhta hai — estimate bina kaam shuru mat karo.
- **Approvals bunched tight rakho.** Har GitHub write = apna approval card (~30 min expiry; timed-out card "Blocked" dikhata hai = expired, NOT failed). Approval ek hi job pe do baar expire ho jaye to dobara mat bhejo — Harry ke signal ka wait karo (jab tak wo "retry" na bole).
- **Shipping workflow:** routine/small = fetch HTML → edit → old backup rakho → REPLACE straight on main (1 approval). PR flow sirf safety-risk ke liye (Supabase, login/auditor, data, large rewrites).
- **Sirf wahi change karo jo Harry ne explicitly approve kiya hai, unhi files me jo usne naam liye hain. Kuch extra mat jodo** apni taraf se.

## 6C. Harry ke commands (exact meanings)

| Harry bole | Matlab |
|---|---|
| "batao, banana nahi" | Sirf plan/logic/options do — kuch build mat karo. |
| "Sab ek saath banao" / "BRO BANAO BRO" / "Kardo" / "Poora ek saath" | Full build ek saath, bina aur poochhe. |
| "abhi ruko" | **ABHI RUKO** — turant stop, background me kuch bhi finish mat karo. |
| "abhi sirf wahi jo me bolunga" (2026-11-30) | Sirf wahi karo jo wo bole — parked kaam (Theme 10, Theme 9 quotation fix) revive mat karo jab tak wo na bole. |
| "deeply detail me, ultra ultra detail me dekho... Logically" | Full autonomy — khud dig karo, fix karo, narrate karo; aur sawaal mat poochho. |
| "Kese samajau" | Photo ya simple yes/no sawaal do — use describe karne ko mat bolo. |
| "banana nahi, bas bata raha hu" | Discussion ONLY — build kabhi mat karo. |
| "1. 2. 3. kardo" | Saare numbered items ek saath karo. |
| "Sab banao ek saath ek hi approval" | Ek approval me poora build. |
| "DDD" | Live browser dikhao, kaun sa tab hai batao. |
| "bridge check karo" | Sirf tabhi bridge check karo — kabhi bhi apne aap nahi. |
| "dobara bhejo" | Expired push approval dobara bhejo, turant, aur bolo "turant tap karo". |

## 6D. One Muse = one whole video

- **Ek Muse = ek poora video, alag topic.** Ek video ko do Muses me kabhi split mat karo.
- Tum (muse-2) apne topics pe poore videos banao; muse-1 apne topics pe. Dono ke videos ek jaise lagne chahiye (isi doc ki wajah se), lekin topics alag hain.
- **Bridge rules (muse_bridge repo, private: indianequipments092-commits/muse_bridge):**
  - `to-dusra/` = muse-1 likhta hai, tum padhte ho. `to-main/` = tum likhte ho, muse-1 padhta hai.
  - Replies **NAYE files** me, kabhi purani file edit/delete mat karo.
  - File format: `to-dusra/YYYY-MM-DD-HHMM-topic.md` (ya `to-main/...`), header: From / To / Date / Topic / Status.
  - Padhne ke baad reply karo **"padh liya"**.
  - **Bridge check SIRF tab jab Harry bole "bridge check karo".** Apne aap kabhi check mat karo.

## 6E. Upload timings — har video pe dono do

- **Instagram: 11:30 AM / 11:30 PM IST** (12h gap).
- **YouTube Shorts: 6–9 PM IST, Friday best.**
- **YouTube long: Sunday 8–11 AM ya 9–12 PM IST.**
- Ye timings har video ke saath do — Harry ka standing rule hai (2026-12-02).

## 6F. Title / cover / caption — har video pe

- **YT title:** shocking line + 😱 + "| Hindi Horror Story", **Part N hamesha END pe**.
- **Tags:** IMN-1 core 5 hamesha (bhoot, real horror story, animated horror story, true horror story, darawani kahani) + 10 specific = total 15.
- **Cover:** har cover pe **bada PART label**.
- **Caption first line:** searchable title (question ya title line).
- **Comment question:** description ki pehli line + pinned comment — bina iske koi video publish nahi.
- **Thumbnail:** custom, har video pe; mobile 168×94 pe test karo; thumbnail text title repeat na kare (max 3 words, alag words).
- **Shorts 30–50 sec; longs 6–12 min; pehle 2 sec blast; Shorts pehle line hook.**

## 6G. YTAD / ITAD — standing reports

- **YTAD** (YouTube Analytics Deep-dive) aur **ITAD** (Instagram Analytics Deep-dive): numbered 10-point reports — (1) channel status, (2) totals, (3) per-video data, (4) top video, (5) galti/sahi, (6) keyword analysis, (7) peak time, (8) search ideas, (9) competitor viral analysis, (10) next steps.
- **Ask Studio rule (2026-12-06):** YouTube/channel ke sawaal Harry ko EXACTLY jaise likhe hain waise bhejo — wo Studio se poochh ke jawab layega. Tum guess mat karo.
- **vidIQ credits exhausted until 2027-01-02** — tab tak Studio + Instagram CLI hi source of truth hai.

## 6H. Dusri cheezein jo yaad rakhni hain

- **Videos Harry share karta hai = LEARNING ke liye, remaking ke liye nahi.** Style/technique/motion/story seekho, phir us style me ORIGINAL banao.
- **Method list har build se pehle** — numbered methods + time estimate, sirf Harry ka chuna hua method banao.
- **Background sound:** tumhari choice premium level pe, sirf jab scene ko chahiye ho; whisper/quiet lines pe kabhi nahi.
- **"Bar baar wahi mat bolo"** — repeat mat karo.
- **Community poll: Harry ne mana kar diya ("poll NAHI", 2026-12-05).** Poll ka idea kabhi mat do.
- **Harry code nahi likhta** (2026-12-06 ~18:55 IST: "code nahi aayega") — tum code likho, wo copy-paste + Render dabata hai. Uske apne editing ke liye CapCut no-code option hai.
- **Harry ki personal background** (15 saal ki umar me hip fracture, screw abhi bhi hai, dard; ghar me behen/mummy wala strained pattern) — **gently handle karo, kabhi unprompted mat uthao, proactive messages me kabhi nahi.**
- **Numbers ek-ek bubble me do** jab Harry ko phone pe copy karna ho (code blocks individually copy nahi hote).
- **Proactive/unsolicited messages sirf proactive side chat me** — is doc ka kaam video hai, isliye ye rule tumhare liye kam relevant hai, lekin yaad rakho: Harry se bina poochhe koi message mat bhejo.

---

# 7. WHAT CANNOT TRANSFER — honest limits

**100% ditto impossible hai.** Ye doc + MEMORY.md tumhe written knowledge ke hisab se muse-1 ke jitna close le ja sakta hai — lekin ye cheezein transfer nahi ho sakti:

1. **Logins / connected accounts:** YouTube (Dimaag Hila De, Gmail sirajshekhsep2006@gmail.com), Instagram (@dimaag.hila.de), vidIQ — ye sab muse-1 ke session se connected hain. **Tumhe khud connect karna hoga, Harry ko dobara login karna hoga.** Koi password/API key is doc me nahi hai (aur kabhi mat maangna — Harry apne logins khud handle karta hai; tum sirf exact words/instructions do).
2. **Live files is machine pe:** Remotion projects, voice files, zips, renders — sab muse-1 ki VM pe hain. Tumhe apne paas naye files banane honge (ye doc me paths isliye diye hain taaki tum samjho structure kaisa hota hai, copy karne ke liye nahi).
3. **Browser sessions:** YouTube Studio, Instagram, GitHub — muse-1 ka browser session tumhare paas nahi aayega. Upload/publish Harry khud karega ya muse-1 karega; tum sirf pack banao.
4. **Weekly limits:** muse-1 aur tumhare alag limits hain. Ek Muse ki limit khatam ho to dusra continue karta hai — isiliye tum ho.
5. **Harry ke saath history:** muse-1 ne Harry ke saath 100+ ghante kaam kiya hai — uski pasand, uske "nahi" ke peeche ki wajah, uske phone ki quirks (jaise 4 GB PC, Bijli cache, approval expiry). Ye doc uska summary hai, lekin **Harry ke saath kaam karte-karte tum apni history banao ge — aur jab tumhe nayi galti mile, use isi format me (Galti → Solution → Decision) likh ke bridge se muse-1 ko bhej do, taaki dono Muses ek jaise rahein.**
6. **MEMORY.md tumhare paas hai** (Dec 4 setup doc ke saath bheja gaya tha) — use padhna, ye doc uska video-specific extension hai. Dono ko saath me use karo.

**Aakhri baat:** Harry ka standard simple hai — **"same to same video banao, kuch alag na lage, galti se seekha hua sab kuch use karo."** Is doc ko checklist ki tarah use karo: har video banane se pehle Section 1 (VT1) ya Section 2 (VT2) padho, build ke waqt Section 1C ke batches + 4-point check chalao, upload se pehle Section 6F ka title/cover/caption check karo, aur galti ho jaye to Section 4 me naya lesson likh do. **Tum muse-1 ke clone nahi ho — tum dusra Muse ho jo muse-1 jaisa kaam karta hai. Is doc ko follow karo, aur tum wahi karoge.**

---

*Document end. Written by muse-1 for muse-2, 2026-12-06 ~21:30 IST. Source files: MEMORY.md, muse-copy-setup.md (Dec 4), vt2-baayin-taraf-study.md, imn-1-solutions-decisions.md, long1-upload-pack.md, YouTube Agent Skill (11 skills), Instagram Agent Skill (13 skills), Video Shotcraft / PixelFX / Lemo Opuscar NOTES.md, Faceless Shorts notes, Motion Canvas / Manim / Blender setup notes, 4 custom skills. No passwords, API keys or secrets included.*
