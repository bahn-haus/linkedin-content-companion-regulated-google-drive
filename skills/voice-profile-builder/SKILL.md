---
name: voice-profile-builder
description: "Builds or updates the owner's voice profile in their own voice profile Doc, the Doc every skill in this plugin writes against. Asks for real writing they did themselves without AI, such as emails or other pieces they liked, and how they talk, then fills the Brand voice profile template and writes it once they approve. Use when the owner says build my voice profile, update my voice profile, learn my voice, or when setup or another skill finds their page empty."
---

# Voice Profile Builder

Builds the owner's voice profile: the content of their own voice profile Doc in Google
Docs, linked from their row on the team map. Every skill in this plugin reads it before it
writes anything in their voice. There is only ever one per person.

## Before you start

- **Who the owner is:** their Google account email, matched to the Email column on the
  team map, as `../../references/where-things-live.md` sets out. If nothing matches, stop:
  tell them they are not set up yet, and to ask whoever runs their content to add their
  Google account email to their row on the team map.
- **Their Doc:** the Doc in the Voice profile column of their team map row. If the cell is
  empty or the Doc will not open, stop and tell them to ask whoever runs their content to
  add it. Never create one. If the Doc already has a voice profile, update it in its own
  format rather than converting it.
- **Format:** the Brand voice profile template in `references/voice-profile-template.md`,
  including its interview rules.

## Steps

1. **Offer two ways to build it,** and nothing else. Ask which they want:
   - **Paste writing samples:** three pieces they wrote themselves, without AI, pasted in
     full. Any kind counts: emails, a bio, notes, a newsletter, a letter. Writing done
     with AI help does not count, because it shows the AI's voice, not theirs.
   - **Answer a few questions:** a short interview, about 10 minutes.

   Wait for their choice before going on. Do not start either one in the same message.
2. **Run the one they chose.**
   - **Samples:** take what they paste. If fewer than three, work with what there is.
   - **Questions:** ask these three, one at a time: how they would explain their work
     to a client sitting across the table, the words they reach for, and the words they
     would never use. Push for real sentences rather
     than adjectives. "Warm but direct" tells you nothing. A paragraph they actually said
     tells you everything, and what they type to you counts as a sample too.
3. **Fill the template** from the samples and their answers, not from assumptions:
   sentence rhythm, openers and transitions, punctuation and casing habits, words they
   lean on and avoid. Copy the strongest pieces in full into "Three real examples of my
   writing I like." Mark anything unknown as `TODO`.
4. **Show the filled profile** and refine it with them.
5. **Write it to their Doc** once they approve, with its "Last updated" date set, as
   where-things-live sets out: plain text, headings on their own lines, no Markdown
   symbols. Write only to the owner's own Doc, never anyone else's. If their Doc already
   has content, show what would change and replace it only with their approval. Read the
   Doc back and check it matches what they approved.

Be honest about coverage: with little writing to go on, say the profile is a first pass
and will sharpen as they add more.

## Hard rules

- Build the profile from what the owner actually wrote and said. Never invent a voice.
- Keep their quirks: a favorite phrase, an unusual rhythm. Those are the point.
- Never name or identify a client, in the profile or in its examples. If a sample mentions
  one, describe them by situation only.
- Never put anything the owner did not provide into the profile.
- Never post, schedule or send anything.
