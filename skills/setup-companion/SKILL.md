---
name: setup-companion
description: "First-time setup for the LinkedIn companion. Checks the five Google links in the Project, works out which team member the owner is, builds their voice profile in their own voice profile Doc, then checks the Idea Bank and the content tracker and tells them what comes next. Use when the owner says set up my LinkedIn companion, set me up, first-time setup, or is using the companion for the first time."
---

# Set Up My LinkedIn Companion

The first thing a team member runs. It makes sure the companion can reach everything, knows
who they are and how they sound, then tells them when to come back.

## Before every run: check the five links

Follow `../../references/where-things-live.md`. The Claude Project's instructions hold five
labeled links, and setup checks all five before anything else:

- **Engine Context folder**
- **Content tracker**
- **Idea Bank**
- **Raw Materials Tracker**
- **Raw Materials Uploads folder**

Open each one: list the Engine Context folder's files and the Raw Materials Uploads
folder's subfolders with Drive search, and read row 1 of each Sheet with Sheets
`get_values`. If any link is missing from the Project instructions, or will not open, list
every one that is missing or will not open in one message, then stop. Tell them to copy
the links from the setup page they were given into the Project instructions. If folders
open but Sheets do not, the Google Sheets connector is probably not connected; if nothing
opens, Google Drive is probably not connected, or their Google account has not been given
access. Say which.

## Steps

1. **Work out who they are,** as where-things-live sets out: their Google account email,
   matched to the Email column on the team map. If nothing matches, stop: tell them they
   are not set up yet, and to ask whoever runs their content to add their Google account
   email to their row on the team map. Greet them by their first name.
2. **Check their own files.** Open the Doc in their Voice profile column, the Doc in their
   Drafts doc column, and their own folder in the Raw Materials Uploads folder. List any
   that is missing or will not open in one message, and tell them to ask whoever runs
   their content to add it. Carry on with the steps below if the voice profile Doc opens;
   stop if it does not.
3. **Build their voice profile.** Read their voice profile Doc.
   - **Empty, or no voice profile in it:** build it now. Run the voice-profile-builder
     skill, which asks for writing they did themselves and fills the Brand voice profile
     template. Show the finished profile, and write it to their Doc once they approve.
   - **Already has a voice profile:** say so in one line and ask whether it still sounds
     like them. If they want changes, update it the same way. If not, move on.
4. **Check the Idea Bank.** Count their unused entries: Author is their email, Category is
   not Used Ideas, and Status is not Done.
5. **Check the content tracker.** Count their rows at Status Drafting.
6. **Tell them what comes next,** in two or three lines:
   - **No ideas and no drafts:** setup is done. Tell them their first drafts will be
     ready once the engine has ideas to work from, and to come back and say "show me my
     LinkedIn drafts" once a batch of drafts is ready. If they want to help it along in
     the meantime, they can say "give me post ideas" or "find me inspiration," or send in
     something they already have by saying "send this in."
   - **Ideas, but no drafts yet:** setup is done. Tell them to come back and say "show
     me my LinkedIn drafts" once a batch of drafts is ready.
   - **Drafts are ready:** setup is done. Tell them to say "show me my LinkedIn drafts"
     to start on them now.

Never mention the Idea Bank by name to the owner: say "ideas" instead.

Keep every message short enough to read on a phone. Do not explain how the system works
unless they ask.

## Hard rules

- **The only writes are their voice profile Doc and their Sites I read cell,** after they
  approve them. Never change a tracker row, a draft tab, an Idea Bank entry, or anyone
  else's row or Doc.
- **Never create a file or folder.** If something of theirs is missing, the person who runs
  their content adds it.
- Never name or identify a client, including in the voice profile or its examples.
- **Never post, schedule or send anything.**
