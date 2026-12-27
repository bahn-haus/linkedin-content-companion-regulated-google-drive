# LinkedIn Content Companion (Regulated, Google Drive)

The owner's side of the LinkedIn Content Engine (Regulated), for teams that run the system
in Google Drive, Docs and Sheets. Helps the person whose name is on the posts finish their
drafts and send in their own material. It never posts, schedules or sends anything, and it
never names or identifies a client, even with permission.

Every skill here works on LinkedIn posts drafted by the content engine for your personal
profile. Each post is a tab in your own drafts Doc and a row in the content tracker. The
companion finds your posts itself, shows you each change, and updates the tab once you
approve. When you're done editing, send the post to Compliance review. The team's
compliance reviewer approves it before it goes out.

## What's inside

- **setup-companion.** Run this first, once. It checks your links, works out which team
  member you are, builds your voice profile in your voice profile Doc, and tells you when
  to come back for your first drafts. Say "set up my LinkedIn companion."
- **show-my-drafts.** Start here every week. Shows your drafts for the week, the gaps that
  need you, and what you can say to improve a draft. Say "show me my LinkedIn drafts."
- **rewrite-hook.** Three new hooks for a draft, in your voice: one counterintuitive, one
  built on a moment of yours, one a bold claim. Say "rewrite the hook."
- **fix-stiff.** Rewrites a stiff draft as a direct, honest conversation with one person,
  in your voice. Say "this sounds stiff" or "this doesn't sound like me." Afterward it
  offers to add a real moment or opinion of yours.
- **fix-close.** Asks what you think the point of the post is, then offers three closing
  options built from your answer. Say "fix the close."
- **tighten.** Shortens and simplifies a draft while keeping your wording and every fact.
  Say "tighten this."
- **voice-compliance-check.** Flags anything that could identify a client and anything that
  breaks the Regulation doc, before you send a post to Compliance review. Say "check this."
- **fill-in-the-gaps.** Finds what a thin draft is missing, such as a real moment or a
  number, or works in a moment, opinion or phrase of yours. It asks you only about those,
  and works your answers in. Say "fill in the gaps" or "make it mine."
- **fix-review-changes.** When the compliance reviewer sends a post back (Status
  Changes requested), it shows each of their comments, proposes a change for each, and
  updates the post once you approve. Say "fix the changes on [post]."
- **send-to-compliance.** Sets a finished post's Status to Compliance review in the content
  tracker and marks its tab IN REVIEW, including a post the reviewer sent back. Say "send
  this to compliance." Sent one too early? Say "pull it back to drafting" to keep editing.
- **linkedin-humanizer.** Removes AI tells. Every editing skill runs it on its result
  before handing it back, so you never need to ask for it. It checks writing only.
- **voice-profile-builder.** Builds or updates your voice profile Doc from writing you did
  yourself, such as emails, and how you talk. Say "build my voice profile."
- **brainstorm-posts.** Suggests post ideas from the content strategy, weighted by your
  pillar mix. You pick 5, answer a few quick questions about each, and each one is sent in
  as starting material for your posts. Say "give me post ideas."
- **find-news.** Finds recent news and content that fits your pillars, from
  trusted sources and the sites you read. You pick what to keep, give your take on each,
  and each one is sent in as starting material for your posts. Say "find me news."
- **send-in-material.** Sends in something you already have, exactly as is: pasted
  text, a link, photos or files. Photos and files go to your own folder in Raw Materials
  Uploads. Nothing is edited or summarized. Say "send this in."

`references/where-things-live.md` says where every file lives and how each skill reads and
writes it.

## Before you start

1. **Connect Google Drive, Google Docs and Google Sheets to Claude,** signed in with the
   Google account that's on your row of the team map. Your account needs edit access to
   the content tracker, the Raw Materials Tracker, your own drafts Doc, your own voice
   profile Doc, your own folder in Raw Materials Uploads and the team map, and view access
   to the Engine Context folder and the Idea Bank.
2. **Create a Claude Project** for your LinkedIn work and put five links in its
   instructions:

   ```txt
   Engine Context folder: [link]
   Content tracker: [link]
   Idea Bank: [link]
   Raw Materials Tracker: [link]
   Raw Materials Uploads folder: [link]
   ```

   Every skill reads your context from Google Drive, fresh, every time: the team map (who
   you are, your pillar weights and your links), your voice profile, Writing rules,
   Regulation, Content strategy, ICP and Offer.
3. **Check your team map row.** The companion knows who you are by matching your Google
   account email to the Email column on the team map. Your row links to your voice profile
   Doc and your drafts Doc.

## How to use it

Start with "show me my LinkedIn drafts" to see this week's posts and any gaps. The first
time, it checks your voice profile Doc, and if it's empty, it offers to build your profile
with you. Then ask about one of your posts by name and say what you want: "rewrite the hook
on my RMD post," "tighten my post about the business sale," "check my drafts." Every edit
runs through the humanizer and is checked against your voice profile, and nothing is
written to your drafts Doc until you approve it. Run "check this" last. Then say "send this
to compliance." The team's compliance reviewer approves it and moves it to Scheduled.
If the reviewer sends it back, their notes are comments on the post and its Status is
Changes requested: say "fix the changes on [post]," then send it to compliance again.
