---
description: What the bot can see, what it keeps and for how long, who can read it, how the dashboard is protected, and your rights over your data.
---

# Security and privacy

This page is a summary. The full text is in the [Privacy Policy](https://interaction-bot.com/privacy) and the [Terms of Use](https://interaction-bot.com/tou), which prevail.

## What the bot can see

The bot asks Discord for the minimum it needs:

* **Servers, channels, roles and members**, to know where to translate, greet, give roles and follow invitations;
* **Messages and their content**, to translate them, detect their language and answer the FAQ;
* **Reactions**, for the [flag translation](translation/flags.md) and the [reaction roles](management/reaction-roles.md);
* **Voice states**, to join voice channels for [text to speech and transcription](audio/voice.md) and for [recording](audio/recording.md);
* **The audit log**, when the bot has the *View Audit Log* permission, to know who did an action (see the [event log](management/event-log.md)).

## What it keeps

The bot keeps **your configuration** (channels, roles, languages, rules, options, FAQ entries, the state of the features, the premium state) so that it can apply it. It stops keeping it when the bot leaves the server.

| What | How long |
| --- | --- |
| **Messages to translate** | Not kept. They are not stored in a database and do not appear in the logs. |
| **Context of the language detection**: the last messages of a member, to read a short message in the right language | In memory only, for 10 minutes. Never in a database or a file. A server can set how many messages are used. |
| **Recordings** of a voice channel (one track per speaker, encrypted) | 24 hours, or 7 days on a Premium server. |
| **Transcriptions of a recording** (encrypted) | With the recording they belong to. |
| **Cloned voices** and their voice sample (the feature is no longer offered) | Until you delete them. |
| **Invitation journal** (who joined with which invitation) | The period chosen by the server (30, 90, 180 or 365 days), or until the server deletes it. |
| **Honeypot catches**, with the first 300 characters of the message as evidence | 30 days. |
| **Banner images** of the welcome messages | Until they are deleted, or the bot leaves the server. Up to 10 per server. |
| **Bot profile**: the nickname and the bio you chose, and their state | While the bot is on the server. |
| **Bot profile images** (avatar and banner) | **Never kept**: they go to Discord and are forgotten. |
| **Event log** | **Not kept**: the events are written to the channels you chose, and Discord keeps them there. |
| **AI assistant**: the conversation | Not kept once it ends. The log of the changes it made, and the request counters: 90 days. |
| **Your account**: Discord ID, username, avatar, and your preferences | Until you delete your account or your data. |
| **Action journal** of a server (who did what) | 90 days at most, shorter if the server chooses. |
| **Diagnostic logs** (when the server owner turns them on) | 7 days. |
| **Error logs** without personal data | 30 days. |
| **Purchases** (link with Stripe, subscriptions, invoices) | While a subscription runs. Billing records are kept as the law requires. |

Discord also keeps the messages that the event log writes to your channels: they are as safe as any message of your server.

## Who can read the data

* The data is only accessible to the administrators of Interaction Bot.
* Language detection runs on **our own** server. This data is not sent anywhere.
* **AI model providers** receive some data, through OpenRouter, a service that forwards each request to the company that hosts the model. They receive only what a feature needs:
  * **translation**: the text of the message to translate;
  * **text to speech**: the text to read aloud, for every voice, and never anyone's voice;
  * **speech to text**: the voice to transcribe (live transcription, voice messages, and the tracks of a recording when its member asks for the transcription);
  * the **AI configuration assistant**: the messages of the administrator who started the conversation, the earlier messages of that conversation, and the settings it reads or changes. See [AI setup](management/ai-setup.md#privacy).
* **What protects it.** A request carries no Discord ID: in a text to translate, mentions, channels, roles and custom emojis are replaced by numbers. On every request, OpenRouter must use only hosts that declare *zero data retention* (they do not store the text, the audio or the answer once processed, and they do not train on it). Google's hosts are excluded, except for text to speech (below). If no host meets this, nothing is sent and the feature does not answer. A member who opted out of message or voice processing is not sent.
* **Google, for text to speech only.** The free voices that Kokoro does not cover (Kokoro makes the free standard voices in English, Spanish, Italian, Portuguese, Japanese, Chinese and the French woman's voice) and all premium voices are made by Google's Gemini text to speech, on a Google endpoint with zero data retention. Only the text read aloud is sent, never anyone's voice or a Discord ID. Under the terms of OpenRouter and Google, Google may keep for up to 90 days a request that its safety filters flag as abusive.
* **What it does not promise.** OpenRouter keeps technical information about each request (model, number of tokens or seconds, time, cost), without your message, your voice or a Discord ID. OpenRouter and the hosts can check requests for abuse, in particular child sexual abuse material, and keep what is flagged as the law requires (for Google, see above). These providers are outside the European Union, in particular in the United States; the transfers rely on the safeguards of the GDPR (the EU-US Data Privacy Framework or standard contractual clauses). The models, and so the hosts, can change: the [Privacy Policy](https://interaction-bot.com/privacy) names the current ones.
* The bot never uses your data to train models.
* Recordings are encrypted. A recording can only be downloaded by the member who started it.
* The bot never sells your data and never uses it for advertising.

## The dashboard

* You log in with your **Discord account** (OAuth). The bot never sees your Discord password. The dashboard asks Discord for your identity and the list of your servers; the list is not stored.
* You can only configure the servers where you have the *Manage Server* or *Administrator* permission and where the bot is present. The bot checks it again at every save.
* The bot only posts in channels **of the server** that owns the configuration.
* The connections to the website use HTTPS. The website has no advertising or analytics cookie.

## Voice features

* The bot listens to a voice channel **only while a transcription or a recording is running**: started by a command, by the automatic mode you enabled, or from the Activity.
* A recording is announced: a message in the text channel, a spoken announcement, and the nickname of the bot (*Recording*) for as long as it records.
* Voice time is limited per server and per day: 30 minutes on a free server, 1 hour on a day with a vote on top.gg, and unlimited on Premium. The counter restarts at midnight UTC. The bot leaves when no human remains.

## Premium and ages

* Discord requires its users to be at least 13 years old.
* Buying Premium is reserved for people aged **18 or over**. You confirm it when you buy.

## Your rights

Log in on the website and open **Account**, then **Privacy**:

* **Download my data**: a ZIP with your account data, your preferences, what the features keep about you, your own voice tracks and your lines in the transcriptions of recordings, your cloned voices, your purchases and your use of the AI assistant.
* **Delete my data**: removes your voice from the recordings, the recordings you started, your cloned voices and your preferences.
* **Delete my account**: all of the above, plus the link with your Patreon account and your Stripe purchase data. Cancel a running Stripe subscription first.

In Discord, the command `/privacy` explains what the bot keeps about you, with your opt-outs:

* **Stop recording me**: the bot no longer records your voice, and the live transcription ignores it.
* **Do not process my messages**: the bot no longer translates, reads aloud or analyses your new messages, and the AI assistant refuses to read them. The event log of a server is still written, because it is the record of that server.

For any other request, write to the address of the [Privacy Policy](https://interaction-bot.com/privacy). Your rights include access, copy, deletion, objection and restriction.

## Report a problem

If you found a security problem, please contact the [support](https://support.interaction-bot.com) privately and do not publish it.
