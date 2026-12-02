# VOA English Academy

A personal offline-oriented study site for VOA Learning English:

- Level 1: 52 lessons
- Level 2: 30 lessons

## Current import status

- Level 1 lessons 1–52: transcript JSON files imported.
- Level 1 lessons 1–52: complete.
- Level 2 lessons 1–30: course JSON files imported. Lessons 25–30 include original study summaries, expanded high-frequency phrase sets, American IPA vocabulary cards, grammar examples, original multiple-choice quizzes, speaking prompts, short official transcript excerpts and links to the full official VOA pages.
- Level 2 lessons 25–30: study records and official media links imported; all six records now include expanded practical expression sets. The short transcript excerpts are not represented as full transcripts.
- Each imported lesson records its official VOA page and official MP3 URL where available. Lesson 8 currently has an official video page but no separate MP3 link exposed on the transcript page; the site links to the official video rather than inventing an audio URL. Lessons 23 and 45 include third-party song performances; song lyrics are omitted and their MP3s are excluded from the offline-cache batch pending separate rights clearance.
- MP3 files are downloaded on demand into the browser's separate Cache Storage using the site's sequential cache control. They are not currently committed as MP3 binaries in this GitHub repository.
- Offline playback has been user-tested successfully for Level 1 Lesson 4. Other lessons must be cached and tested individually or through the sequential batch action.

## Offline behavior

The service worker precaches the site shell and all imported lesson JSON files. Audio is downloaded one file at a time to a separate persistent browser cache. The batch action skips audio already present in that cache and stops on the first failure to avoid uncontrolled data use. Browser cache is local to the browser profile/device; clearing site data or browser storage can remove it.

## Deployment

GitHub Pages: Settings > Pages > Deploy from a branch > `main` > `/(root)`.

## Source and reuse

Source credit: **VOA Learning English — https://learningenglish.voanews.com/**.

VOA Learning English states that its own texts, MP3s, photos and videos are in the public domain and may be reprinted for educational and commercial purposes with credit to learningenglish.voanews.com. This does not extend to third-party material embedded in VOA pages (for example, material credited to news agencies or other rights holders). Third-party material is excluded from this project unless its reuse rights are separately verified.

Official course catalogues:
- Level 1: https://learningenglish.voanews.com/p/5644.html
- Level 2: https://learningenglish.voanews.com/p/6765.html

This is an independent personal learning index and is not an official VOA website.

- The six Level 2 lessons 25–30 now include 6 vocabulary items with American IPA and bilingual examples, 3 grammar examples, 3 original review questions, and 2 speaking prompts per lesson. These additions are original study aids, not full official transcripts.
- The home page has a dedicated sequential button for caching only Level 2 lessons 25–30; it stops on the first failure. The repository `audio_offline` flag remains false because each browser cache is local to that device; use the on-page download result and then play the cached MP3 offline to verify it.
