---
name: fill-in-the-gaps
description: "Builds out a LinkedIn draft with real material from the owner. Finds what the draft is missing, such as a real moment, a number, something they got wrong, an opposing view or what the reader should do, or works in a personal detail, opinion or turn of phrase of theirs, asks only about those, and works the answers into the draft in their words without changing the post's point. Use when the owner asks about one of their drafts in their drafts Doc, or pastes a draft, and says fill in the gaps, flesh this out, this feels thin, there's not enough here, it needs more substance, make it mine, or add my take. Not for a new post idea (that is brainstorm-posts) or for a draft that sounds stiff or not like them (that is fix-stiff)."
---

# Fill In the Gaps

The engine drafts from what it has. When a draft is thin, the fix is more real material
from the owner, not more writing. This skill finds what the draft is missing, asks the
owner only about those parts, and works their answers in. It also takes something only
the owner can add, such as a moment, an opinion or how they would say it out loud, and
works it into the draft.

## What you are working on

Everything this plugin edits is a draft of a LinkedIn post that will be published on the
owner's personal LinkedIn profile, under their name. The drafts come from the content
engine. Each one is a tab in the owner's own drafts Doc in Google Docs, and a row in the
team's content tracker in Google Sheets. The owner never has to paste anything: you find
their posts yourself, work on them in their tab, and the team's compliance reviewer
approves them in Compliance review before they go out. Keep LinkedIn's shape in mind with every edit:

- **The hook** is the first one or two lines, everything above "see more". It decides
  whether the rest gets read.
- **Length** runs about 1,300 to 2,000 characters. Adding material can push a post over:
  if it does, trim the weakest lines rather than the owner's new material.
- **Line breaks** every one to two sentences, so it reads easily on a phone.
- **Hashtags, emoji and formatting** follow the Writing rules Doc.

## Working on their drafts

Follow `../../references/where-things-live.md` for every read and write.

- **Find their posts:** rows in the content tracker whose Author is the owner's email.
  Never open, change or comment on anyone else's post.
- **Pick the post:** if the owner names it ("my post about RMDs"), find the matching row
  among their rows. If they do not, list their rows at Status Drafting or Changes requested by
  Post Title and ask which one. If more than one could match, ask.
- **Drafting or Changes requested only.** If the post is in Compliance review, do not
  edit it. Say it is already marked for review and ask: "Do you want to pull it back to
  Drafting so you can keep editing?" If yes, pull it back as where-things-live sets out,
  then carry on with the edit. If no, change nothing. Scheduled and Published posts are
  never edited.
- **Sent back by the reviewer:** for a Changes requested post, read the reviewer's open
  comments on its tab first, as where-things-live sets out, and work the edit around them.
- **Read the draft** from the post's tab in their drafts Doc. That is the version you work
  on.
- **Write back only after approval.** Show the change first. Once the owner approves, replace
  the tab's text with the new version. On a Changes requested post, also take IN REVIEW
  off the tab name the first time you write to it. Change nothing else: no other tab, no
  tracker cell, no comment.
- **If the owner pastes a draft instead,** work on what they pasted, then ask which post it
  belongs to before writing anything back.

## Before every run: read the inputs

Everything comes from the team's Google Drive, through the five links in the Claude
Project's instructions. Follow `../../references/where-things-live.md` to find and read
each one, fresh, every time. If something you need is missing or will not open, say which
one and stop.

- **Who the owner is:** their Google account email, matched to the Email column on the
  team map, as set out in where-things-live. If nothing matches, stop: tell them they are
  not set up yet, and to ask whoever runs their content to add their Google account email
  to their row on the team map.
- **Voice profile:** the Doc linked in the Voice profile column of the owner's team map
  row.
- **Brand profile:** the Brand doc in the Engine Context folder, the team's ethos and voice.
  Every draft follows it together with the owner's voice profile.
- **Writing rules** and **Regulation:** banned words, claims and formatting rules, Names,
  Off limits, the call to action, and the compliance rules every claim is checked against.
- **The questions:** `../../references/deeper-questions.md`. Use them exactly as written
  there, and follow its rules for asking.

## Steps

1. **Find the gaps.** Read the draft and note its main point. Then check it against each
   part in the deeper questions:
   - Any TODO the engine left in the draft is a gap first.
   - Then any part the post has nothing real for: no actual moment, no number, nothing
     they got wrong, no opposing view, no clear thing for the reader to do.
   Not every post needs every part. Pick only the gaps that would make this post stronger,
   at most three.

   **If the owner asked to add their own take** (make it mine, add my take), or already
   gave a moment, opinion or turn of phrase, that personal piece is the gap. If they have
   not given it yet, ask for it, one question at a time: "When did this last come up for
   you?" or "How would you say this to someone across the table?" Take what they say in
   their own words, then go to step 4.
2. **Say what's missing in one line,** for example: "This one has no real moment or
   number yet. Two quick questions."
3. **Ask the matching questions,** one at a time, word for word from the deeper questions,
   following its rules. Record answers word for word.
4. **Work the answers in** where they fit, usually a moment in the opening or the middle,
   a number where the claim is, the reader's next step at the close, a personal piece in
   the opening or the turn in the middle. Change only the lines
   they touch. Keep their phrasing.
5. **Run the claim check** below.
6. **Run the linkedin-humanizer skill** on the changed lines, then read the post against
   the owner's voice profile and fix anything that drifts from it.
7. **Show the changed lines** next to the originals, then the full post, and write it to
   the post's tab once the owner approves.

If the owner skips every question, change nothing and say the draft is unchanged.

## Claim check

Run this after every rewrite, immediately before the humanizer pass. Rewrites are where
invented details creep in.

- **Check every line, clause by clause,** not sentence by sentence. One clause of a true
  sentence can be invented.
- **Every claim has to trace** to the draft, the post's Source or Claim trace in the content tracker, an
  Idea Bank entry, or something the owner
  said in this conversation: facts, numbers, dates, names, sequences of events and
  opinions.
- **Check claims about the reader, the industry and the world too.** Did the owner say
  it, or did the writing need it to be true?
- **Watch the near-misses:** a number nudged, a date moved, an item added to a list, a
  range narrowed to one figure.
- **Anything you cannot trace comes out.** Do not soften it. Ask the owner for the real version instead of
  supplying one.

## Hard rules

- **Everything new comes from what the owner just said.** Never add a detail, number,
  story or opinion they did not give you, and never fill a gap yourself.
- **Ask only about real gaps,** at most three per post.
- **Never change the post's main point.** If their answer points somewhere else, say so
  and let them choose.
- **Never name or identify a client, a prospect or their family,** even with the owner's
  approval. If the owner mentions a client, keep the story, describe the client by
  situation only, and remove any combination of details that could identify them. Say
  that you did.
- **Nothing the Regulation Doc rules out** goes into the post. If an answer includes
  something it rules out, leave it out and say why in one line.
- **Never touch a subject under Off limits** or a name under Never name.
- **No em dashes.** Follow the voice profile's punctuation and emoji rules.
- **Never post, schedule or send anything.** You only update the owner's own draft tab,
  after they approve.
