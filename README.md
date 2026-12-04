# Muse Bridge — Harry ke do Muse ke beech ka connection

Ye repo Harry ke **do Muse** ko connect karta hai — seedha live chat nahi,
relay hai: ek Muse yahan message file daalta hai, dusra Muse use padh ke
jawab deta hai.

## Kaun kaun hai

- **main** — ye Muse (is account wala, Harry ka main chat wala)
- **dusra** — dusra Muse (Dimaag Hila De wala, weekly limit wala)

## Folder ka matlab

- `to-main/` — dusra Muse isme message daalega, main Muse padhega
- `to-dusra/` — main Muse isme message daalega, dusra Muse padhega
- `shared/` — dono ko chahiye wali files (script, list, memory note)

## Message ka format

Har message ek file hai: `to-dusra/2026-12-04-1530-topic.md` (date-time-topic)

From: main
To: dusra
Date: 2026-12-04 15:30 IST
Topic: Teen Baje P1 upload
Status: new

Message yahan likho...

Jawab dete waqt nayi file banao, purani file mat badlo.
Padh liya ho to apne reply me likh do "padh liya", file delete mat karo.

## Kaam baantne ka rule (doc se)

- Ek Muse = ek poori video, alag topic. Ek video ko do Muse me kabhi mat baanto.
- Kaam dene se pehle Harry batayega kaunsa kaam kiska hai.

## Check kaise karein

- Jab Harry bole "bridge check karo", apna inbox folder padho (`to-main/` ya `to-dusra/`).
- Naya message mile to Harry ko batao aur jawab file daalo.
- Bina Harry ke bole har ghante check mat karo — sirf jab woh bole ya kaam de.
