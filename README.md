# Kota Blokira: Jeda Dulu, Baru Klik

An Indonesian-language Roblox-style educational short about spotting deepfakes and checking health/product claims before sharing or paying.

## Project target

- **Runtime:** 120 seconds
- **Format:** vertical 9:16
- **Language:** Bahasa Indonesia
- **Style:** fast-cut, first-person Roblox Story animation
- **Core mnemonic:** J.E.D.A. — Jeda, Amati, Dobel-cek, Aman bertransaksi
- **Main cast:** Dika, Nenek Rosa, Sari, Raka, and a fictional deepfake mayor

## Project files

- `videos/kota_blokira/script.txt` — narration script.
- `videos/kota_blokira/production.md` — storyboard beats, character and texture directions, sound cues, localization and QA notes.
- `videos/kota_blokira/project.json` — machine-readable project settings.

## Production status

This repository currently contains the written production package, not a rendered MP4. The supplied Roblox Story Kit relies on a local Blender/Python workspace and Flashloop for generated voice, character sheets, textures and cover art. Those services and the local rendering environment are not connected in this chat, so no render, voiceover, generated image or cover is being represented as complete.

## Important production checks

1. Generate and test a short Indonesian voice sample first. The kit's default voice instructions use English; this project must use Indonesian (`id`) if supported.
2. Configure faster-whisper transcription/alignment for Indonesian and review the resulting word timestamps.
3. Build final shot boundaries from the processed voice timestamps. The storyboard in `production.md` is a beat-level plan, not a claim that exact word-indexed shots have been rendered.
4. Verify all reporting channel names, phone numbers and URLs from official sources immediately before final export. The supplied brief mentions OJK 157, CekRekening and Aduan Konten but does not provide the complete final-card URLs.
5. Keep medical claims clearly fictional and misleading. The story must not imply that a product cures diabetes; Nenek continues following her doctor's treatment.
6. Raka's hand poses are symbolic animation only. Do not label them as accurate Indonesian Sign Language (BISINDO) or other sign-language translation without review by a qualified Deaf language consultant.

## Supplied reference

The project is based on the user's brief and the supplied Roblox Story Kit archive. Follow the kit's own `SKILL.md` and `engine/PLAYBOOK.md` when setting up the local production workspace.
