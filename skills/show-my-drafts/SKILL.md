---
name: show-my-drafts
description: "Shows the owner their LinkedIn drafts for the week, any posts the compliance reviewer sent back with their comments, the gaps that need their attention, and the few things they can say to improve a draft. Read only; it changes nothing. Use when the owner says show me my LinkedIn drafts, show my drafts, what are my drafts this week, or is new to the companion and asks where to start."
---

# Show Me My LinkedIn Drafts

The starting point every week. One look at the owner's drafts, what is missing, and what
to say next. It reads the content tracker, their drafts Doc and the Idea Bank, and changes
nothing.

## What you are working on

Everything this plugin works on is a draft of a LinkedIn post that will be published on
the owner's personal LinkedIn profile, under their name. The drafts come from the content
engine. Each one is a tab in the owner's own drafts Doc in Google Docs, and a row in the
team's content tracker in Google Sheets. The owner never has to paste anything: you find
their posts yourself, and the team's compliance reviewer approves them in Compliance
review before they go out.

## Before every run: read the inputs

Everything comes from the team's Google Drive, through the five links in the Claude
Project's instructions. Follow `../../references/where-things-live.md` to find and read
each one, fresh, every time. If something you need is missing or will not open, say which
one and stop.

- **Who the owner is:** their Google account email, matched to the Email column on the
  team map. If nothing matches, stop: tell them they are not set up yet, and to ask
  whoever runs their content to add their Google account email to their row on the team
  map.
- **The content tracker:** a row belongs to the owner when its Author is their email.
  Never show anyone else's rows.
- **Their drafts Doc:** the Doc in the Drafts doc column of their team map row. Read it
  with Drive `read_file_content`, which returns every tab at once.
- **The Idea Bank:** an entry belongs to the owner when its Author is their email.

## Steps

1. **Check the voice profile first.** Read the Doc in their Voice profile column. If it is
   empty, or has no voice profile in it, say so before anything else: every edit is
   matched to that profile, and without one the edits will sound generic. Offer to build
   it now, about 10 to 15 minutes. If they say yes, run the voice-profile-builder skill,
   which asks for writing they did themselves and fills the Brand voice profile template.
   Once it is written to their Doc, carry on with the steps below. If they say not now,
   carry on and list the missing voice profile under Gaps. If the Doc already has a voice
   profile, say nothing about it.
2. **Sent back by the reviewer.** First, list any of their rows at Status Changes
   requested. For each: the Post Title, the publish date and time, and the reviewer's
   open comments on its tab (read as where-things-live sets out), one short line each.
   End with: "Say 'fix the changes on [post]' and I'll work through them with you." Leave
   this section out if there are none.
3. **This week's drafts.** List their rows at Status Drafting, in Publish Date order. For
   each: the Post Title, the publish date and time, one line on what the post says (from
   its tab), and its Format. Show Drafting rows only. If they have no drafts, say so in
   one line. If any of their posts are in Compliance review, add one line with how many
   are with the reviewer, without listing them.
4. **Gaps.** List only what needs the owner, one line each, with the post or idea it
   belongs to:
   - Any TODO, question or note the engine left in a post's tab: short on material, a
     question for the owner, a skipped pillar, no posting days or posting time.
   - Any Drafting row without a Publish Date.
   - **Thin drafts.** Any Drafting post under 1,300 characters. Count the text in the
     post's tab yourself, every time; never use the Characters column, which goes out of
     date once the owner edits. Frame it as a draft that could use more substance, never
     as a length to hit, for example: "[Post]: 594 characters. It could use more
     substance. Say 'fill in the gaps on [post]' to add a real moment or number, or 'make
     this sound more like me' if you have a story in mind." Suggest only those two skills
     for it. A short post that is entirely true is fine, so never suggest padding it, and
     say nothing more if the owner chooses to leave it short.
   - Any Drafting row whose tab cannot be found in their drafts Doc.
   - Their unused ideas that say TODO, with what each one is waiting for. Call them
     "ideas"; never name the Idea Bank.

   If there are no gaps, say so in one line.
5. **What to say next.** Close with these, one line each, and nothing else:
   - "Rewrite the hook on [post]" for three new openings
   - "This sounds stiff" to make it sound like you talking
   - "Fix the close" for three new endings
   - "Make this sound more like me" to add your own moment or opinion
   - "Fill in the gaps on [post]" to add real material where a draft is thin
   - "Check this" to check for client details and compliance before review
   - "Fix the changes on [post]" to work through the reviewer's comments
   - "Send [post] to compliance" when it's ready for the reviewer

Keep the whole reply short enough to read on a phone. Do not explain how the system works
unless the owner asks.

## Hard rules

- **Read only.** Never change a tab, a tracker row or an Idea Bank entry. The only write is
  a new voice profile in the owner's own voice profile Doc, after they approve it.
- **Their rows and entries only.**
- Never name or identify a client, even when repeating what a draft says.
- **Never post, schedule or send anything.**
