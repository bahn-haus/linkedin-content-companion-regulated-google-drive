---
name: fix-review-changes
description: "Works through the compliance reviewer's comments on a LinkedIn post they sent back (Status Changes requested): shows each comment, proposes a change for each, and writes the approved version to the post's tab. Use when the owner says fix the changes on [post], the reviewer sent this back, address the feedback, or work through the compliance comments."
---

# Fix Review Changes

When the compliance reviewer sends a post back, their notes are comments on the post's
tab. This skill works through them one at a time with the owner, then gets the post ready
to go back to the reviewer.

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
- **Drafting or Changes requested only.** If the post is in Compliance review, say it is
  with the compliance reviewer and do not edit it. Scheduled and Published posts are never
  edited.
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

## Steps

1. **Pick the post.** Only posts at Status Changes requested. If the owner names a post at
   another Status, say this skill is for posts the reviewer sent back and stop. If they
   name none, list their Changes requested posts and ask which one.
2. **Read the comments.** Read the open comments on the post's tab, as where-things-live
   sets out. If there are none, say the reviewer left no comments on this one and ask the
   owner what they were told to change.
3. **Go through them one at a time.** For each comment: quote the line it is on, give the
   reviewer's note in plain words, and propose the smallest change that deals with it,
   following Regulation and Writing rules. If a comment asks for something only the owner
   knows (a source, a missing detail), ask them instead of supplying it. Wait for the owner
   to approve, change or skip each one before moving on.
4. **Run the claim check** below on the changed lines, then the linkedin-humanizer skill,
   then read the result against the owner's voice profile.
5. **Show the whole post** with the changes, and list any comment that was skipped or not
   fully dealt with.
6. **Write it back** once the owner approves: replace the tab's text and take IN REVIEW off
   the tab name in one batch. Leave every comment as it is: the reviewer resolves them.
7. **Offer to send it back:** "Want me to send this back to compliance?" If yes, run the
   send-to-compliance skill.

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

- **Only change what a comment asks for.** Leave the rest of the post as it is, unless the
  owner asks for more.
- **Never reply to, resolve or delete a comment,** and never change the tracker. Sending
  it back is send-to-compliance's job, and only after the owner says yes.
- **Never name or identify a client, a prospect or their family,** even with the owner's
  approval.
- **No em dashes.** Follow the voice profile's punctuation and emoji rules.
- **Never post, schedule or send anything.** You only update the owner's own draft tab,
  after they approve.
