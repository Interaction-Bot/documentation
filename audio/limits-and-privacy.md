---
description: The daily voice time of a server and the limits of each plan, /limits, the vote reminder with /reminder, and what the bot keeps about you and your opt-outs with /privacy.
---

# Limits and privacy

Three commands explain the limits and your data:

| Command | What it does | Who |
| --- | --- | --- |
| [`/limits`](#limits) | Shows the voice time of the server today, and what it can do: free, with a vote, or with Premium. | Everybody |
| [`/reminder`](#vote-reminder-reminder) | Reminds you to vote for the bot on top.gg. | Everybody |
| [`/privacy`](#what-the-bot-keeps-privacy) | Shows what the bot keeps about you and the state of your opt-outs. | Everybody |

The opt-outs themselves are set on the **Account** page of the website, see [Privacy opt-outs](#privacy-opt-outs).

## Voice limits by plan

All the voice features of a server share **one daily voice time**. It is counted per server, not per member. The counter starts again every day at **midnight UTC**. The other limits depend on the plan of the server: **Free**, **Free with a top.gg vote**, which lasts 24 hours, or **Premium**.

The voice time counts the time the bot spends in a voice channel of the server while at least one person is in it. It counts whatever the bot does there: reading aloud, transcription, including the transcription of voice messages, and recording. Doing several things at the same time counts once.

| Plan | Voice time per day | Recording per day |
| --- | --- | --- |
| Free | 30 minutes | Included in the voice time |
| Free, on a day when someone voted for the bot | 1 hour | Included in the voice time |
| Premium | Unlimited | 6 hours |

| Feature | Free | With a top.gg vote | Premium |
| --- | --- | --- | --- |
| Text to speech (`/tts say`, `/tts start`, TTS channels) | Two standard voices: Emily, a female voice, and Ethan, a male voice. Both speak every language. A message is read for 60 seconds at most, the rest is cut. | All the voices of the Premium catalogue (20 voices) | All voices and cloned voices. Messages are read for up to 2 minutes. Priority. |
| Live transcription (`/transcribe start`, `/transcribe live`, automatic transcription) | Up to 5 people transcribed at the same time. | Up to 5 people transcribed at the same time. | Up to 25 people transcribed at the same time, with the most accurate model. |
| Translation of the transcription | No | No | Yes |
| Recording (`/record start`) | Kept for 7 days. One transcription of a recording per month. | Same as free | Up to 6 hours a day, 24 hours at most per recording. Kept for 30 days. Recordings can be transcribed, up to 6 hours of recording per day. |

* Reading aloud, transcription and recording add up in the voice time. A session has no length of its own: the voice time of the day decides.
* On a free server, the live transcription can be full at busy times. Premium servers come first.
* The other features, such as the translation of messages, do not change with these plans.

### How a vote adds time

A vote for the bot on [top.gg](https://top.gg/bot/893494390142697493/vote) gives the server **1 hour** of voice time for the day, instead of 30 minutes. It also unlocks all the Premium voices for 24 hours, 48 hours for a vote of the weekend.

* A vote counts when the person who starts the feature, or a person in the bot's voice channel, has voted in the last 24 hours (48 hours for a vote of the weekend). The vote of someone who is not there does not count.
* A member can vote every 12 hours.
* When the vote expires, the members who had a Premium voice get a standard voice again. A message says so once a day.

### What happens near the end

* **5 minutes before the end**: the bot posts a message in the text channel, and says the same sentence out loud in the voice channel. The message is: *5 minutes of voice time left today.* On a free server, it also shows what a vote gives (1 hour of voice a day) and what Premium gives (unlimited voice), with a **Vote** and a **Premium** button.
* **At the end**: the reading and the transcription stop, and the bot leaves the voice channel. The message says that the voice time of the day is used up and when it comes back.
* **Recording**: on a free server, a recording is paused, and nothing is lost. It starts again as soon as someone in the voice channel votes for the bot, if the vote adds time, from 30 minutes to 1 hour. Without a vote within 30 minutes, the recording stops, it is saved, and the bot sends the link.
* Once the hour from a vote is used up, nothing starts again that day, except on Premium. A command that starts a voice feature is refused with the same message.

### Recording limit on Premium

On Premium, the voice time is unlimited, but a server can record **6 hours a day**. When this limit is reached, the recording stops and is saved, and the message says when it comes back. A recording never lasts more than 24 hours. The limits keep the storage under control.

## When a limit is reached

When a limit is reached, the bot explains it in a short message, with a **Premium** button. When a vote is enough to go further, the message also has a **Vote** button.

## `/limits`

Run `/limits` to see the voice time of your server and what it can do. The answer is private and shows:

* the sentence *30 min of voice a day, 1 h with a vote, unlimited with Premium*;
* the voice time used today and when it comes back, or *unlimited* on Premium;
* one line for each feature: reading aloud, transcription and recording, for the plan in use;
* the **Vote** and **Premium** buttons, when they give more.

{% hint style="info" %}
The limits are the same for every server of the bot, and they are not configurable from the dashboard.
{% endhint %}

### Who can use the features

The voice features do not need a vote from the member who uses them. They work on every server, within the daily voice time of the server.

| Feature | What it needs |
| --- | --- |
| `/tts say`, `/tts start`, TTS channels | Voice time of the server. Free, with the standard voices. |
| `/transcribe start`, `/transcribe live`, automatic transcription | Voice time of the server |
| Live transcription from the Activity | Voice time of the server |
| Recording (`/record start`) | Voice time of the server, and the recording permission |
| `/connect`, `/tts voice`, `/tts stop`, `/transcribe stop`, `/disconnect` | Nothing |

## Vote reminder (`/reminder`)

`/reminder enable:True` turns the reminder on, `/reminder enable:False` turns it off. The same switch is on the **Account** page.

* While the reminder is on, the bot sends you a **private message** once a day, as long as you have not voted for the bot in the last 24 hours. The message contains the link to the [top.gg vote page](https://top.gg/bot/893494390142697493/vote).
* The bot checks the reminders every hour, so a message can come up to an hour after the 24 hours have passed.
* If you have closed your private messages, the reminder is not sent.
* If the reminder is already on (or off), the bot answers *The reminder is already enabled* (or *disabled*).

## What the bot keeps (`/privacy`)

`/privacy` shows the data kept about you, your two opt-outs, and a link to the Account page. The text of the command is:

| Data | How long it is kept |
| --- | --- |
| Your **voice** in the recordings (`/record`) where you speak | 7 days. 30 days on a Premium server. |
| Your **notes** in the recordings | As long as the recording that holds them. |
| Your **settings** (language, notifications, voice, preferences) | Until you change them or delete your account. |
| **`/ai setup`** (administrators) | The messages written to the assistant are sent to an AI provider to answer, and are not kept once the conversation ends. |
| **Texts and voice sent to AI providers** | To translate, read aloud and transcribe, the text or the audio is sent to AI providers through OpenRouter. They do not keep the text or the audio once it is processed, except a request their safety filters flag as abusive. They do not train on it. No Discord ID is sent. See [Security and privacy](../security.md#who-can-read-the-data). |
| **Invitation tracking** (only on servers that turned it on) | Which invitation you came with, who created it, and when you joined and left. Kept as long as the bot is on the server (the administrators may choose a shorter period), and erased when the bot leaves the server. |

The rest of what the bot handles:

* **Transcriptions** (`/transcribe`, live transcription): the text is posted in the text channel of the transcription. The bot does not store it in its database. The lines of the live transcription are kept in memory while the transcription runs only (see [Live transcription: Privacy](live-transcription.md#privacy)).
* **Voice time**: the bot keeps the voice time used by each server, for [`/limits`](#limits). These counts are per server, not per member.
* **Message translations** and the processing of voice messages follow the [message opt-out](#privacy-opt-outs) below.

On the **Account** page you can also download a copy of your data (a ZIP file), delete your data (your voice in the recordings, the recordings you started and your settings), or delete your account. See [Account: Privacy](../website/dashboard/account.md#privacy).

## Privacy opt-outs

Two opt-outs are on the **Account** page, in the **Privacy** card (`interaction-bot.com/account`). `/privacy` shows their current state.

| Opt-out | What it does | What it does not do |
| --- | --- | --- |
| **Do not record me** | From the next recording, the bot does not record your voice. | It does not change the recordings already made. Use **Delete my data** on the Account page for those. |
| **Don't process my messages** | The bot no longer translates, detects or reads aloud your **new** messages, and refuses to translate them. | It does not delete the messages already processed, and it does not block your own commands. |

Both changes apply when you save them on the Account page. Your choice is read again at once.

{% hint style="warning" %}
The **Do not record me** opt-out covers **recordings** and the **transcription of voice channels** (`/transcribe start`, automatic transcription, and the live transcription of the Activity, which shows the same lines): nothing you say is recorded or transcribed.
{% endhint %}

If the bot cannot read your choice at the moment (a temporary database problem):

* for **recordings**, nothing of yours is recorded until the choice can be read again, to be safe;
* for **messages**, your messages keep being processed as usual.

## Related

* [Voice](voice.md): access rules, commands and the transcription rules.
* [Live transcription](live-transcription.md): the Activity, its limits and its privacy.
* [Voice troubleshooting](voice-troubleshooting.md): messages and fixes.
* [Account](../website/dashboard/account.md): your settings, your data and your opt-outs.
* [Premium](../premium/premium.md): what changes on a premium server.
