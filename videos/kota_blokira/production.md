# Production plan — Kota Blokira

## 1. Creative premise

In Kota Blokira, anything shared without checking becomes real. Anything checked and proven false disappears. The impossible rule turns the spread of misinformation into a visible story mechanic.

Dika is not an all-knowing hero: he is the first person who shares the deepfake. The story avoids blaming older people. Nenek Rosa is treated with dignity; the scam is designed to persuade anyone.

## 2. Beat-level storyboard

The timing below follows the supplied brief. Final shot boundaries must be re-created from the processed Indonesian voice timestamps. Target the kit's rapid-cut grammar (roughly 50–60 cuts/minute) and keep camera motion in every shot.

| Time | Beat | Visual direction | Camera / sound |
|---|---|---|---|
| 0:00–0:06 | Hook | Whip into Dika's house entrance; fictional fake mayor appears on the porch holding a generic bottle. Dika reacts. Mayor's lips visibly lag behind the voice. | Whip pan, crash zoom; whoosh, poof, glitch |
| 0:06–0:16 | World rule + society | A resident hesitates over Share; a bakso seller checks a phone while stirring; a teacher checks a source at the board. Cut to Dika and Nenek on the sofa. | Fast location cuts; click, chat |
| 0:16–0:30 | The deceptive offer | Tablet ad and generic “BOTOL AJAIB” poster. Nenek looks hopeful and holds her phone. | Push-in and inserts; ding, aww |
| 0:30–0:40 | Cloning escalation | Dika's expression shifts from almost scolding to empathy. Fake mayors pop out of the screen, multiplying from one to two to ten. Fake stalls appear in the park, school and market. | Whip, top-down crowd shot; layered poof, crowd, rise |
| 0:40–0:49 | Urgency + realization | Countdown notification: “STOK HABIS 10 DETIK”. Nenek's finger hovers over Pay. Dika notices the world's rule can be used in reverse. | Handheld shake, close-up, whip to “DICEK = LENYAP”; beep, alarm, rise, sparkle |
| 0:49–0:56 | J — Jeda | Dika raises a hand. All fake mayors freeze mid-motion. Nenek pauses and takes a breath. | Slow orbit after abrupt stop; whoosh, brief silence |
| 0:56–1:08 | E — Amati | Sari inspects with a magnifying glass. Raka contributes through symbolic hand poses and large on-screen text. Inserts show odd blinking, lip-sync delay, unstable face edges and a suspicious hand. One fake mayor vanishes. | Alternating close-ups and inserts; glitch, pop; overlay “PETUNJUK, BUKAN BUKTI” |
| 1:08–1:17 | D — Dobel-cek | Phone shows a generic official-city-account search with no matching announcement. Generic “CEK IZIN EDAR” board. Sari reads the label aloud; Raka types it large. Highlight “SEMBUH TOTAL”, “TANPA EFEK SAMPING”, “CEPAT, STOK HABIS”. | Screen insert and reaction close-ups; buzzer, poof |
| 1:17–1:24 | A — Aman bertransaksi | Generic official-platform basket and cash-on-delivery symbols. Cross out personal-account transfer and OTP sharing. One hundred fake mayors disappear. | Push-in then wide payoff; ding, soft boom, poof |
| 1:24–1:45 | Payoff | Nenek admits she nearly believed it. Dika reassures her without blame. They report the scam; the last fake mayor shrinks away. Nenek continues her doctor-directed medication. The town cheers; Sari and Raka high-five. | Gentle close-in, report-channel inserts, wide celebration; cheer, confetti, coin |
| 1:45–1:55 | Button | Phone rings. A cat video claims “investasi pasti untung”. Everyone turns and says “JEDA DULU, BARU KLIK!” Crash zoom to the talking cat. | Ding, meow, rimshot |
| 1:55–2:00 | End card | High-contrast J.E.D.A. mnemonic and verified reporting channels. Keep clear of the auto-caption safe area. | No narration; short musical resolve |

## 3. Cast and build notes

- **Dika (13, narrator):** kid face preset, messy hair, blue shirt. Curious and impulsive; his first share is part of the story.
- **Nenek Rosa:** bun hair, glasses, soft cardigan. Warm, intelligent, and never played as foolish.
- **Sari:** bob hair, girl face preset, glasses; carries a magnifying glass.
- **Raka:** short hair, plain face, small headset/headband as a visual identifier. He is Deaf and actively helps solve the problem. The kit rig cannot produce verified sign language: use symbolic hand poses plus clear text, and do not present the gestures as accurate BISINDO or another sign language without qualified review.
- **Fake mayor:** entirely fictional; must not resemble a real public official. Mustache face, slick hair, glitch treatment.
- **Town:** colorful block-style park, school, market and Dika's home.

## 4. Texture / image asset prompts

Use generic fictional interfaces and labels only. Do not reproduce real platform interfaces, logos, government seals or agency logos.

1. **BOTOL AJAIB poster (3:4):** front-facing, bright but suspicious generic health-product poster; large readable title “BOTOL AJAIB”; fictional bottle; no logos, no medical certification marks, no real brand.
2. **Tablet ad (16:9):** generic fictional video-ad screen showing the fake mayor and the fictional bottle; no real app UI or platform branding.
3. **DICEK = LENYAP board (16:9):** simple bold text, high contrast, no logo.
4. **CEK IZIN EDAR board (16:9):** generic checklist sign with a blank document and a red cross; no BPOM seal or other agency branding.
5. **Official-account search screen (9:16):** fictional generic phone screen, clearly labelled “AKUN RESMI PEMKOT BLOKIRA”; no real social platform UI or logos; show no matching post for the alleged product.

## 5. Sound design

Use supplied kit SFX where available:
- Hook / reveals: whoosh, poof, glitch, pop.
- Phone / urgency: ding, click, chat, alarm.
- Crowd / multiplication: crowd, rise.
- Verification: buzzer, sparkle.
- Payoff / button: cheer, confetti, coin, meow, rimshot, soft boom.

Every audible onomatopoeia and major camera reveal should have a matching cue. Keep music below narration and duck it while speech is present.

## 6. Indonesian localization and accessibility

- Set voice generation language to Indonesian (`id`) if the selected model supports it. The kit's default instructions specify English (`en`); do not assume Indonesian cloning quality. Generate a short test first and listen before committing to the full narration.
- Set faster-whisper language to Indonesian (`id`) for alignment. Inspect `audio/words.json` and correct mismatched words manually.
- Keep one-word-at-a-time captions as specified by the kit. Use a font with full Indonesian character support, high contrast and safe margins.
- Raka's dialogue must remain accessible through visible text, not gesture alone.

## 7. Accuracy and safety checks before export

- The “Botol Ajaib” and its cure claim are fictional scam content, not medical advice. Make the deceptive nature unmistakable. Do not imply that diabetes can be cured by a bottle or that prescribed treatment should be stopped.
- Preserve the line that Nenek continues medication from her doctor. For real health concerns, the story directs viewers to a doctor or pharmacist.
- Visual glitches (blinking, lip sync, face edges, fingers) are clues only, never proof of deepfake. Keep the explicit warning: “PETUNJUK, BUKAN BUKTI”. A convincing deepfake may look polished.
- Do not shame Nenek or suggest only older adults are vulnerable.
- Do not show, request or expose an OTP. Make the warning clear: never share it.
- Confirm the official reporting channel names, numbers and URLs from their official sources before publishing. The supplied brief names OJK 157, CekRekening and Aduan Konten but does not include a complete URL list; the final card must not contain guessed links or unverified contact details.
- Do not show actual personal bank-account details, phone numbers, or real identities.

## 8. Rendering checklist

- [ ] Indonesian voice sample approved for pronunciation and natural delivery.
- [ ] Full voiceover generated and aligned with language `id`.
- [ ] Word timestamps reviewed; shot boundaries keyed to actual narration.
- [ ] Character sheets and generic textures generated.
- [ ] Every shot has camera motion and readable framing.
- [ ] SFX cues align with impacts, reveals and onomatopoeia.
- [ ] Captions support Indonesian characters and do not cover faces or end-card information.
- [ ] End-card channels independently verified.
- [ ] Full MP4 reviewed frame-by-frame and watched with sound.
- [ ] Vertical 9:16 export checked on a phone-sized preview.
