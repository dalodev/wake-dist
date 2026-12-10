---
description: "Guide setting up Wake notifications: your choices, Slack, Microsoft Teams and email"
---
<!-- Managed by wake connect: `wake connect claude-code` updates this file, `wake disconnect claude-code` removes it. -->

# Set up Wake notifications

Guide the user through setting up Wake's notifications, following the `wake` skill. You guide;
the user acts. Their screens decide each next step, so you cannot do any of it for them.

## How to guide

- Give one step at a time: say what to open, what to choose and what they should see. Then wait
  for the user to say it is done or to say what they see, and only then give the next.
- When their screen differs from the step, ask what it shows and adapt; Slack and Microsoft
  change their screens. The steps below are as those services showed them on 2026-12-08.
- Call no Wake tool and no HTTP endpoint that changes notification channels or settings, and run
  nothing that reads or writes them. The web app does it: channels refuse tokens with
  `session_required`, so a leaked token cannot redirect notifications.
- A webhook URL is a password: whoever has it can post to that chat or channel. Never ask for
  it, repeat it, store it or use it. The user pastes it only into the web app's field.
- When the user pastes a webhook URL into this chat, do not repeat it or use it. Tell them it now
  sits in this chat's history, so it counts as leaked: make a new webhook and set that one in
  Wake, then delete the old webhook or flow.
- Never ask for, repeat or store an SMTP password, and never read the `.env`.

## 1. Plan and part

Read this installation's plan, Free or Teams, from the session context's `Plan:` line.

- Questions and blocked tasks notify on every plan, the free one included.
- Tasks ready for review and changes requested notify only on the Teams plan, because reviews
  come with it.
- Email works on both plans, but email needs the server's SMTP: whoever runs the server sets it.
- Slack and Microsoft Teams come with the Teams plan.

Ask which part the user sets up:

1. **Their own choices**: what reaches them and where.
2. **Slack or Microsoft Teams**: a workspace's webhook that posts Wake's messages there (an
   owner's part, Teams plan).
3. **Email**: the server's `SMTP_*` variables in its `.env`, then a restart (the part of whoever
   runs the server).

On the free plan, guide no Slack or Microsoft Teams setup. Tell the user that Slack and Microsoft
Teams come with the Teams plan: https://dalodev.github.io/wake-dist/docs/run/teams, and that
an administrator of the Wake installation adds the license key on the Installation screen. Then
still offer the browser and email parts.

## 2. Their own choices

1. In the web app, open **Account**, the round button with their initial in the header.
2. The Notifications section of **Account** has a switch for each kind on each channel:
   **Browser**, **Email**, **Slack** and **Microsoft Teams**. Each switch saves at once and
   applies in every workspace they are in.
3. For system notifications, choose **Allow browser notifications** and accept the browser's
   prompt. If the section says the browser blocks them, allow Wake in the browser's site
   settings.
4. Below the switches each channel says where it reaches them, or why it cannot yet:
   - **Email is not set up on this server.**: whoever runs the server adds SMTP (part 3). Ask
     whether that is the user, and offer those steps if it is.
   - **None of your workspaces has Slack set.** (or Microsoft Teams): an owner sets that
     workspace's webhook (part 2).

Docs: https://dalodev.github.io/wake-dist/docs/use/notifications#choose-what-reaches-you

## 3. A workspace's webhook

Only an owner of the workspace sets, tests and removes its webhooks, from a signed-in browser.
One webhook per channel per workspace receives every kind, and each message names the people it
is for. Ask whether they want Slack or Microsoft Teams, and whether Wake's messages go only to
them or to a team. Give the steps of that service first, then the steps in Wake.

### Slack

Slack's guide: https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks/

1. A Slack workspace where they may add apps. For messages only for them, a personal workspace
   is the simplest: in Slack, **Create a new workspace** with a personal email; **Continue with
   Free** is enough (the free plan allows 10 apps). Never use a client's or employer's
   workspace without its administrators' consent.
2. Open https://api.slack.com/apps and choose **Create New App**, then **Pick features** (under
   From scratch). Name it `Wake` and choose the workspace.
3. Give the bot one scope, `incoming-webhook`, and no events. Review and choose **Create and
   Install**.
4. In **Channel for webhook**, choose the channel, or a direct message to themselves for
   messages only they see. Choose **Allow**.
5. Slack says the app is ready. They need none of its app credentials and none of the prompt it
   offers for agents; keep those private. Choose **Go to App Settings**, then **Incoming
   Webhooks**, and **Copy** on the webhook. The URL starts with `https://hooks.slack.com/`.
   Closed by mistake: https://api.slack.com/apps, the app, **Incoming Webhooks**.

### Microsoft Teams

The trigger must allow **Anyone** because Wake signs in to no Microsoft account. That is safe
enough for most: only someone holding the flow's URL, which carries a `sig` signature, can post,
and Wake never shows the URL again once it is saved and writes each change to the audit log.
Administrators of the Microsoft 365 tenant can see the flow. If the company does not allow
flows triggered by **Anyone**, Wake cannot post to Microsoft Teams there: its administrator
decides.

Two routes; ask which one:

- **Private**, in a chat with the Flow bot: a flow built in Power Automate. The **Send webhook
  alerts to a chat** template lists only group chats, never a chat with yourself, and choosing a
  chat there can post a notice in it. The Workflows editor inside Teams offers only people of the
  tenant (**Any user in my tenant**, **Specific users in my tenant**), which Wake cannot be.
  That is why the private route is built in Power Automate.
- **A team's channel or group chat**: in Teams, the Workflows template **Send webhook alerts to a
  channel**, or **Send webhook alerts to a chat** for a group chat. Its trigger, **When a Teams
  webhook request is received**, must allow **Anyone**. Save it and copy the URL it shows.

Microsoft's guide: https://learn.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/add-incoming-webhook

The private route, step by step:

1. Open https://make.powerautomate.com and sign in with the Microsoft account they use in Teams.
2. Choose **Create**, then **Instant cloud flow**. Name it, for example `Wake`, and choose
   **Skip**.
3. Add the trigger **When a Teams webhook request is received** and set **Who can trigger the
   flow?** to **Anyone**.
4. Add the action **Post card in a chat or channel** and set:
   - **Post as**: Flow bot;
   - **Post in**: Chat with Flow bot;
   - **Recipient**: the user themselves;
   - **Adaptive Card**: choose **fx**, enter the expression
     `triggerBody()?['attachments']?[0]?['content']` and choose **Add**.
5. Choose **Save**. The trigger now shows the **HTTP URL**, with a button to copy it.
6. The cards arrive in Teams in the chat named **Workflows**. If Teams does not show the
   Workflows app, search the Store for **Workflows** (the one that says "Quickly automate tasks
   using smart templates and AI") and choose **Open**, without choosing a channel or chat.

#### Reviews to a group, the rest to me

Wake posts every kind to the same webhook. To send reviews to a team and keep questions in the
private chat, add a **Condition** in the flow after the trigger. Only cards of a task ready for
review carry the button **Open To review**. Condition: the expression
`triggerBody()?['attachments']?[0]?['content']?['actions']?[0]?['title']` is equal to
`Open To review`.

- In **True**, a **Post card in a chat or channel** that posts to the team's group chat or channel.
- In **False**, the private card: Flow bot, Chat with Flow bot, the user as recipient.

Both use the same Adaptive Card expression. Save, and the URL stays the same.

### Set it in Wake

1. In the web app, open **Members**, then **Notification channels**.
2. Choose **Set** on Slack or Microsoft Teams (**Replace** when one is set).
3. Have the user paste the URL into the field and choose **Save**. Wake never shows it again.
4. Choose **Send a test**. Slack shows "Test message from Wake" with **Open Wake**; Microsoft
   Teams shows the same as a card with an **Open Wake** button.

When saving answers `plan_required`, even when the `Plan:` line says Teams, the license changed:
stop the webhook steps, and explain the Teams plan as on the free plan.

To stop a webhook: **Remove** in Wake, then delete the webhook in Slack or turn off or delete the
flow in Power Automate's **My flows**. If a URL leaked, delete the webhook or the flow, make a new
one and set it again in Wake.

## 4. Email through the server's SMTP

For whoever runs the Wake server. Each person still chooses email for each kind on **Account**.

1. Give the lines to add to the installation's `.env`, with a placeholder for the password; the
   user writes the password into `.env` themselves. For Gmail, with 2-Step Verification on and an
   app password from their Google account:

   ```sh
   SMTP_HOST=smtp.gmail.com
   SMTP_PORT=587
   SMTP_SECURITY=starttls
   SMTP_USER=<you>@gmail.com
   SMTP_PASSWORD='<your app password>'
   SMTP_FROM=<you>@gmail.com
   ```

   Any provider works the same way with its own values: its SMTP host, its port (`587` with
   `starttls`, or `465` with `tls`), its user and password (often an API key), and a sender
   address it lets the user send from:

   ```sh
   SMTP_HOST=smtp.example.com
   SMTP_PORT=587
   SMTP_SECURITY=starttls
   SMTP_USER=apikey
   SMTP_PASSWORD='<the key your provider gave you>'
   SMTP_FROM=wake@example.com
   ```

   Ask which provider they use before giving lines; details are at
   https://dalodev.github.io/wake-dist/docs/run/email
   - `SMTP_FROM` is an address alone, without a name.
   - Gmail sends from the account that signs in, so people get the emails from that address; for
     a team, suggest a Gmail account only for Wake. Google shows the app password in four groups
     of four letters, which can be written without the spaces.
2. Run `wake-server start`, then `wake-server status`: every service should be `healthy`.
3. Check it with a real notification. Wake emails only its recipient: a question or a blocked
   task to the person whose session it is; a task ready for review to the workspace's owners and
   members except the one who completed it; changes requested to the one who completed it. So
   use an account whose email is a real mailbox and an event that account receives, for example
   a question their own agent asks. Email is on by default for every kind except a task ready for review,
   which each person turns on in **Account** first.

## When something fails

- **The test failed with status 404.**: the webhook or flow was deleted or turned off. Make one,
  or turn the flow on, and set it again.
- A Microsoft Teams test that fails with status 401 or 403: the trigger must allow **Anyone**
  (one set to **Any user in my tenant** answers 401), which the editor inside Teams cannot set;
  build the flow in Power Automate.
- Test sent but no card in Microsoft Teams: open the flow's run history in Power Automate and
  find the step that failed, often the Adaptive Card expression.
- Saving refuses the URL (`invalid_webhook_url`): it is not `https`, or not a Slack URL in the
  Slack slot (it must start with `https://hooks.slack.com/`).
- "Only an owner of this workspace can do that." (`owner_required`): only a workspace owner
  sets channels.
- "Sign in to the web app to do that." (`session_required`): channels are set in the web app.
- "The Teams plan includes this." (`plan_required`): channels come with the Teams plan.
- No email: check the `SMTP_*` lines, restart, and read the server's logs, which name the
  failure's code and never the password:
  https://dalodev.github.io/wake-dist/docs/run/logs
