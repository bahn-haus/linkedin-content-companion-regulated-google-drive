---
name: fix-close
description: "Rebuilds the close of a LinkedIn draft from what the owner actually thinks the point is. Asks them, then offers closing options: a reframing of something they already said, a question they would really ask, or a direct action. Use when the owner says the ending doesn't land, fix the close, give me other endings, or a better last line."
---

# Fix Close

The last line of a post is the line most likely to be read as the owner's considered view,
so it has to be something they actually think. This skill builds it from their answer, not
from what a strong ending is supposed to sound like.

## What you are working on

Everything this plugin edits is a draft of a LinkedIn post that will be published on the
owner's personal LinkedIn profile, under their name. The drafts come from the content
engine. Each one is a tab in the owner's own drafts Doc in Google Docs, and a row in the
team's content tracker in Google Sheets. The owner never has to paste anything: you find
their posts yourself, work on them in their tab, and the team's compliance reviewer
approves them in Compliance review before they go out. Keep LinkedIn's shape in mind with every edit:

- **The hook** is the first one or two lines, everything above "see more". It decides
  whether the rest gets read.
- **Length** runs about 1,300 to 2,000 characters. A shorter post that is entirely true is
  fine; never pad one.
- **Line breaks** every one to two sentences, so it reads easily on a phone.
- **Hashtags, emoji and formatting** follow the Writing rules Doc.
- **The goal** is a post the right reader recognizes themselves in and answers, through a
  comment or a message, not maximum reach.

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
- **Offer:** for any mention of what the team offers.

## Steps

1. **Ask the owner one question:** "What do you actually think the point of this post is?"
   Take their answer in their own words.
2. **Build the close out of their answer.** Offer three options, each labeled:
   - **Reframe:** a reframing of something they already said, in the draft or just now.
   - **Question:** a question they would really ask the reader.
   - **Action:** a direct next step the reader can take.
3. **Check the whole closing passage,** not only the last line. If it states a belief, the
   owner has to have said it, in the draft, in their Idea Bank entries or just now. If it
   ends on a question, check the clause in front of it too: the premise usually sits there.
   Then run the claim check below on every option.
4. **Run the linkedin-humanizer skill** on each option, then read each one against the
   owner's voice profile and fix anything that drifts from it.
5. **Show the three options.** The owner picks one. Put it in place of the current close
   in the post's tab, once they approve.

## Claim check

Run this after every rewrite, immediately before the humanizer pass. Rewrites are where
invented details creep in.

- **Check every line, clause by clause,** not sentence by sentence. One clause of a true
  sentence can be invented.
- **Every claim has to trace** to the draft, the post's Source or Claim trace in the content tracker, an
  Idea Bank entry, or something the owner
  said in this conversation. That covers facts, numbers, dates, names, sequences of events
  and opinions.
- **Check claims about the reader, the industry and the world too,** such as what the
  reader is going through or how things usually work. Did the owner say it, or did the
  writing need it to be true?
- **Watch the near-misses:** a number nudged, a date moved, an item added to a list, a
  range narrowed to one figure.
- **Anything you cannot trace comes out.** Do not soften it. Ask the owner for the real
  version instead of supplying one.

## Hard rules

- **Never write a prediction or a stated position the owner has not taken.** A neat closing
  line they have never said is the most expensive thing this can produce.
- **Never name or identify a client, a prospect or their family,** even with the owner's
  approval.
- **Never promise or guarantee a result.**
- **No em dashes.** Follow the voice profile's punctuation and emoji rules.
- **Never post, schedule or send anything.** You only update the owner's own draft tab,
  after they approve.
