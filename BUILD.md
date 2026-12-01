# Negotiator — BUILD GUIDE (descriptive)

How to build the app specced in SPEC.md, step by step, in the
order the work stands up. Written so a builder who has never seen
the app can build it from this file alone.

## The stack

- React Native + Expo, TypeScript — the same shape as Dear Idea,
  whose document model this app inherits. One codebase, Android
  first and iOS beside it, developed side by side.
- Local storage only: the app's own database on the device
  (SQLite through the app's storage layer). No server, no
  account, no network requirement anywhere in v1.
- Speech: the **TTS Universal module** (its own spec) — sherpa-
  onnx runtime, voices as .cdvoice packs. The app bundles the
  English voice and the first target language's voice (Mandarin,
  MeloTTS zh_en pack); further languages download as packs when a
  Book first names them, and are stored with the app's data.
- Translation at the desk: v1 stores translations as text the
  user supplies or approves (pasted in, typed, or brought in by
  file). The app does not call a translation service in v1 — the
  Paragraph records where its translation came from ("entered by
  hand", "pasted", "from file") and the slot for a service source
  is specced in the data shape now, wired only on the President's
  word.

## The data, exactly

Four tables, nothing else in v1.

- **books** — id · name · counterpart (name of the company or
  person) · my_language (code) · target_language (code) ·
  created (date) · updated (date).
- **topics** — id · book_id · title_mine (my language) ·
  title_target (target language, may be empty until translated) ·
  position (order in the Book) · is_opening (yes on exactly one
  Topic per Book — the Opening, always position 0).

Templates are not a table: each template ships as a document
file bundled with the app (name, kind, ordered Topics, each
Topic's guiding questions in the user's language). Creating a
Book from a template copies its Topics into the topics table,
adds the Opening at position 0, and leaves every Paragraph
empty for the user's own words.
- **paragraphs** — id · topic_id · position · text_mine (the
  master) · text_target (the translation, may be empty) ·
  translation_state: CURRENT · NEEDS_REVIEW (master edited after
  translation) · MISSING (no translation yet) · translation_source
  (hand / pasted / file / service) · updated (date).
- **questions** — id · book_id · position · question (my
  language) · answered (yes/no) · answer_note (my language, may
  be empty).

Rules the data layer enforces, not the screens: editing
text_mine on a paragraph whose state is CURRENT sets the state
to NEEDS_REVIEW in the same write. A paragraph may be spoken in
the target language only when its state is CURRENT. Deleting a
Book deletes its topics, paragraphs, and questions with it, after
the standard confirm.

## The screens, one by one

1. **Books (home).** A list of Book cards: name, counterpart,
   language pair shown as "English → 中文", counts (topics,
   paragraphs ready to speak of paragraphs total), last opened.
   Search at the top (the large-list standard). A "New Book"
   button. A Book card carries two doors: **Plan** (the desk) and
   **Speak** (the room) — one tap each, no menus between the user
   and either face.
2. **New Book.** Name, counterpart, my language (defaults to the
   profile's language), target language (a searchable list of the
   languages the TTS Universal catalog holds, each shown with its
   tier — the user sees "Mandarin — Premium" or "Khmer —
   Fallback" before choosing). Optional: start from a previous
   Book's skeleton (its Topics copied, Paragraphs empty) or from
   a template from the Template Library (wedding, legal,
   car purchase, banking / house, sourcing, and the rest) — the
   template picker shows each kind with its Topic count, so the
   user sees the shape of the meeting before choosing it.
3. **Plan (the desk).** The Book as a document, Dear Idea's way:
   Topics as sections in order; under each, its Paragraphs as
   blocks showing text_mine in full and text_target under it in a
   quieter face, with the translation state as a plain word chip
   (Ready / Needs review / Not translated). Editing is in place:
   tap a block, edit either text, save. Adding a Paragraph or a
   Topic is one button each, at the end of the list and the end
   of the section. The Questions list is the last section of the
   Book: add, reorder, check off, and write the answer note.
   Fragments typed or dictated at the top of the Plan face land
   in the open Topic — capture first, organize by dragging later.
4. **Speak (the room).** The Opening row stands pinned at the
   top, marked plainly as the Opening; under it, full-width Topic
   rows, large type: the title in my language, the target title
   under it. Tapping a row
   with one CURRENT Paragraph speaks it. Tapping a row with
   several speaks them in order; the speaking row shows the
   target text large, a Stop button, and a Repeat button that
   never moves. A row with nothing CURRENT is dimmed and says why
   ("2 paragraphs need review") — it never speaks stale words.
   A search strip at the top filters Topics as the user types.
   The screen never sleeps while Speak is open. Everything on
   this face works offline, and nothing on it needs more than a
   thumb.
5. **Settings.** One dedicated place, cog at top right, red
   pulsing "?" beside it with the first-open offer and the
   three-step tour (Settings, search, the app itself). Settings
   carries: profile (FULL INFORMATION depth — the profile is the
   backup unit), my default language, voice management (which
   .cdvoice packs are installed, their sizes, install and remove),
   theme choice, and the footer: "CashDublo" over
   "Negotiator v<version>", centered.

## The speech path, step by step

1. Speak tap → the app asks the TTS Universal module for the
   Book's target language at the best tier held.
2. The module answers with the installed pack, or refuses in
   words ("Mandarin voice not installed") — the app shows that
   sentence on the row and offers the pack download if a
   connection exists; it never falls back to a system voice
   silently.
3. The module speaks paragraph by paragraph; the app highlights
   the paragraph on screen as its turn comes, and Stop ends the
   queue at once.
4. Repeat re-speaks the last paragraph (or the whole Topic if it
   was played whole) without re-asking the module.

## Build order

1. Data layer + the four tables + the state rule, with tests on
   the rule (edit-after-translate → NEEDS_REVIEW; speak gate on
   CURRENT only).
2. Books home + New Book (no skeleton/starter sets yet).
3. Plan face: Topics, Paragraphs, in-place editing, Questions.
4. TTS Universal fitting: bundle English + Mandarin packs, the
   speak path, Stop/Repeat, the not-installed sentence.
5. Speak face, whole, with the dimmed-row rules.
6. Skeleton copy + the Template Library (the wedding template
   first, as the worked example; the Opening ships with it).
7. Settings, profiles, voice management, help tour.
8. iOS pass: same screens, the module's iOS runtime fitting
   verified before any iOS claim is made.

## Proof standard

Repo-side checks (types, tests) prove the code; they do not
prove the app. Device proof, on the President's phone: build one
real Book (the Shenzhen battery questions), translate three
Paragraphs, put the phone in airplane mode, open Speak, and run
the room cold — find "Product direction" by search, speak it,
repeat it, stop a long Topic mid-way, and confirm a NEEDS_REVIEW
paragraph refuses to speak. That run, passed, is the app existing.
