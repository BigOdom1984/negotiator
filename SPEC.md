# Negotiator — SPEC 0.0.0

Named by the President, 2026-12-01 ("the name for now is going
to be called Negotiator"). Founded the same day as "Middleman";
the name and the widened scope below are his ruling, and this
spec supersedes the earlier draft in full.
Staged locally. No repo yet — founding waits on his word.

## What it is

A planning app that carries the user's prepared words across a
language line — in either direction. The user plans an engagement
in their own language: the questions they will ask, the points
they need covered, the answers to what the other side will ask
them. In the room, one tap speaks each prepared paragraph aloud
in the other party's language, clearly, as many times as needed.

It runs both ways because the language line runs both ways. An
English speaker in Shenzhen preparing to meet battery makers,
and a citizen at home whose English is not their first language,
preparing to sit down with a banker about a house — same app,
same shape: write it in your language, have it read to them in
theirs.

The user is never at a disadvantage for not speaking the room's
language: the words are theirs, written when they could think
clearly, from a template that made sure nothing was forgotten.

First uses on record: sourcing in China (batteries in bulk;
companies that take a product from prototype to production); a
legal consultation; buying a car; a banker and a house purchase;
planning a wedding with a wedding professional.

## Templates

The app carries a **Template Library**: one template per kind of
engagement. A template is a skeleton Book — the Topics in the
order that kind of meeting runs, each Topic carrying guiding
questions in the user's language ("What warranty covers the
battery pack, and who honors it here?") and empty Paragraphs for
the user's own words. A template never writes the user's words;
it makes sure the user is asked, in advance, everything that
kind of meeting is known to turn on.

- **Wedding** (his example): the template walks the planner
  through the key points — his count was 21 — venue, date,
  guests, food, music, photographs, flowers, and the rest, each
  one a Topic the user fills in before ever sitting down with
  the wedding professional.
- **Sourcing / manufacturing**, **legal consultation**, **buying
  a car**, **banking / buying a house**, **medical visit**,
  **renting a home** — the same shape, each template's Topics and
  guiding questions written for that room.
- Templates are files the app ships and can grow: a new template
  is a document, not a code change, and the library is expected
  to grow kind by kind.
- A Book can also start blank, or from a previous Book's
  skeleton — the template is a starting shape, never a cage.

## The Opening Paragraph

Every Book opens with the **Opening**: a first Topic that stands
before all others and is spoken first. Its shape is the
President's own words, and the app ships it as a fill-in template
in the user's language, translated ahead like everything else:

> "I have taken the time to outline a few things, and I am using
> this application to translate my ideas into your language, to
  make things go smoother and easier to understand for both of
> us. Please listen completely to the prompts — they will give
> you a very good understanding of what I want to accomplish
> today. Thank you."

The user edits it like any Paragraph — it is their introduction,
in their words — but no Book is without one, and Speak mode
always offers it first. It sets the room's expectation in the
room's language: this person came prepared; listen to the end.

## What it is not

- Not a live translator. "Back and forth" means prepared speech
  in both directions — either language can be the user's, either
  can be the room's. Nothing is translated live in the room;
  every paragraph is written and translated ahead of time, when
  there is time to get it right. That is the whole point.
- Not a trip planner, and not a chat app. Trips are planned
  elsewhere, on the President's word, when he is ready.

## Classification (by resemblance)

- Skeleton: Dear Idea's document model — a document made of
  sections, captured as fragments that accumulate, corrections
  superseding, separate documents never blended.
- Language machinery: SAY's — text in the user's language, text
  in the target language, speech that switches voice by the
  language of the text.
- Voice: the **TTS Universal module** (its own spec, founded the
  same day) — premium voices for every language, packed as
  .cdvoice files on the sherpa-onnx runtime. The app speaks even
  on a phone with no TTS voices of its own, and offline, because
  a factory floor — or a bank office — is not promised a
  connection.
- The delta, the part that is new: the template library of
  engagement kinds, the Opening that frames every meeting, and a
  presentation face built for the room, not the desk.

Platforms: Android first, iOS beside it (developed side by side,
neither waits for the other). Category: business. Subcategories:
productivity, language. (The wedding and life templates pull it
toward life planning as much as business; the category stands as
ruled until the President moves it.)

## The document: a Book

The unit is a **Book** — one engagement, one counterpart, one
language pair, in either direction.

- A Book has a name, a counterpart, the user's language, and the
  room's language. It may be born from a template, from a
  previous Book, or blank.
- A Book's first Topic is always the **Opening** (above).
- A Book is made of **Topics**. A Topic has a title in the user's
  language and one or more **Paragraphs**.
- A **Paragraph** holds two texts side by side: the user's words
  in their language (the master), and the same words in the
  room's language. If the user edits the master after
  translation, the paragraph is marked "translation needs review"
  until the translation is refreshed — the app never speaks a
  translation of words the user no longer stands behind.
- A Book also holds a **Questions list**: the questions the user
  wants answered, checkable as they get answered in the room,
  with a notes line under each for the answer, written in the
  user's language after the meeting.
- Books and Topics are searchable (the large-list search
  standard). In the room, the user finds a point by typing two
  letters, not by scrolling a life's work.

## Translation

- Translation happens at the desk, not in the room: when a
  Paragraph's master text is written or changed, the target
  version is prepared then — by the user, a consultant, or a
  service, as the user chooses per Book — and stored with the
  Paragraph, with its source named in the Paragraph.
- The user can read both texts side by side before any meeting
  and edit either one. The translation is a draft the user owns,
  never a black box.
- A Paragraph with no translation yet is shown plainly as
  "not translated" and cannot be spoken in the room's language
  until it has one.

## The room: Speak mode

- A Book opens in Speak mode with one tap: the **Opening row
  stands first**, then Topics as large, full-width rows — title
  in the user's language, the room's title under it — sized for
  a thumb across a table, fitting between the phone's top and
  bottom bars.
- Tapping a Topic speaks its Paragraphs in the room's language,
  in order, with a visible stop and a repeat button that never
  moves. The screen shows the spoken text large while it speaks,
  so the counterpart can also read it.
- Speak mode works fully offline. The voice's tier (Premium /
  Good / Fallback, from the TTS Universal catalog) is shown in
  the Book — never hidden.

## Fittings (standing standards)

- Settings in one dedicated place, opened by the cog at top
  right; the red pulsing "?" help beside it, with the first-open
  offer and tutorial — this app will be opened under pressure in
  a strange room and must explain itself fast.
- Profiles at the FULL INFORMATION depth — Books hold business
  and personal information per person, and the profile is the
  backup unit for Books, settings, and voice choices.
- Themes: the app takes the themes-module like every other app,
  and Speak mode stays legible in every theme.
- The footer of Settings: "CashDublo" over "Negotiator
  v<version>", centered, two lines.

## Data and privacy

- Books live on the device. A Book is the user's negotiating
  position; it is not uploaded anywhere by the app, and sharing
  one is an explicit export the user starts, file in hand.
- The app asks for no account and works with no connection.

## Open questions (the President's calls)

1. The name stands as Negotiator "for now" — his words; a final
   ruling can come any time.
2. The return direction: when the counterpart answers in their
   language, does a later version capture it — recording,
   transcription, translation back — or does the app stay
   prepared-speech-only by design? (v1: prepared speech both
   directions; the Questions list's notes lines are where answers
   land, written by the user.)
3. First fittings: Mandarin (MeloTTS zh_en in the TTS
   acquisition list) for the China use, and English as the room
   language for the at-home use — both ride the TTS Universal
   catalog's seed voices.
4. Template authorship: who writes each template's Topics and
   guiding questions, and how a template is checked before it
   ships — a wedding template's 21 points must be the right 21.
   (Offered as a work item, not answered here.)
