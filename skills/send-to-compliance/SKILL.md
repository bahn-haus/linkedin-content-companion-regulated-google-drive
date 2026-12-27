---
name: send-to-compliance
description: "Sends one of the owner's finished LinkedIn drafts to Compliance review, including a post the reviewer sent back: sets its Status to Compliance review in the content tracker and adds IN REVIEW to the front of its tab name in their drafts Doc. Use when the owner says send this to compliance, send it to review, move it to compliance review, it's ready for review, or I'm done with this post, send this back to compliance, or I fixed the changes."
---

# Send to Compliance

When a draft is finished, it goes to the team's compliance reviewer. This skill moves it
there and changes nothing else.

## Before every run: read the inputs

Follow `../../references/where-things-live.md` for every read and write.

- **Who the owner is:** their Google account email, matched to the Email column on the
  team map. If nothing matches, stop: tell them they are not set up yet, and to ask
  whoever runs their content to add their Google account email to their row on the team
  map.
- **The content tracker:** their rows are the ones whose Author is their email.
- **Their drafts Doc:** the Doc in the Drafts doc column of their team map row.

## Steps

1. **Pick the post.** If the owner names it, find the matching row among their rows at
   Status Drafting or Changes requested. If they do not, list those rows by Post Title
   and ask which one. If
   more than one could match, ask. One post per request unless they name several.
   - **Already in Compliance review:** say so in one line and stop.
   - **Scheduled or Published:** say so in one line and stop.
2. **Find its tab** in their drafts Doc, as where-things-live sets out. If no tab matches,
   say so and stop.
   - **Changes requested:** read the reviewer's open comments on the tab. List any the
     current draft does not deal with and ask whether to send it anyway. Never resolve or
     reply to a comment: the reviewer resolves them.
3. **Offer the check once.** If the compliance check (voice-compliance-check) has not been
   run on this post in this conversation, ask: "Want me to check it for client details
   and compliance first?" If yes, run it, and come back here only if they still want to
   send it. If no, go on.
4. **Confirm.** Say: "Sending [Post Title] to compliance review. You won't be able to edit
   it here after this." Wait for a yes.
5. **Set the Status.** Read the tracker again, find the row by its ID, check its Author is
   still the owner and its Status is still Drafting or Changes requested, then write **Compliance review** to
   that row's Status cell with Sheets `update_values`.
6. **Rename the tab.** With Docs `update_doc` and an `updateDocumentTabProperties` request
   on that tab's `tabId`, set its title to `IN REVIEW - [Post Title]`. If the tab's name
   already starts with IN REVIEW, leave it.
7. **Check both.** Read the row and the Doc's tab names again. Confirm in one line:
   "[Post Title] is with the compliance reviewer." If one of the two writes failed, say
   exactly which, and do not say it was sent.

## Hard rules

- **Only these two writes:** the post's Status cell, from Drafting or Changes requested to
  Compliance review,
  and its tab name. Never change the post's text, any other cell or tab, or anyone else's
  post.
- **Never move a post to Scheduled or Published,** and never move one back to Drafting.
  The compliance reviewer does that, including Changes requested.
- **Only after the owner says yes** in this conversation.
- **Never post, schedule or send anything.**
