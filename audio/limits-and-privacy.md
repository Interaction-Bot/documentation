---
description: The daily voice time of a server (/limits), the vote reminder (/reminder), what the bot keeps about you and your opt-outs (/privacy).
---

# Limits and privacy

Three commands explain the limits and your data:

| Command | What it does | Who |
| --- | --- | --- |
| [`/limits`](#daily-limits) | Shows the daily voice time of the server: time used, time left and when it starts again. | Everybody |
| [`/reminder`](#vote-reminder-reminder) | Reminds you to vote for the bot on top.gg. | Everybody |
| [`/privacy`](#what-the-bot-keeps-privacy) | Shows what the bot keeps about you and the state of your opt-outs. | Everybody |

The opt-outs themselves are set on the **Account** page of the website, see [Privacy opt-outs](#privacy-opt-outs).

## Daily limits

All the voice features of a server share **one daily voice time**. It is counted per server, not per member. The counter starts again every day at **midnight UTC**.

The voice time counts the time the bot spends in a voice channel of the server while at least one person is in it. It counts whatever the bot does there: reading aloud, transcription, including the transcription of voice messages, and recording. Doing several things at the same time counts once.

| Plan | Voice time per day | Recording per day |
| --- | --- | --- |
| Free | 30 minutes | Included in the voice time |
| Free, on a day when someone voted for the bot | 1 hour | Included in the voice time |
| Premium | Unlimited | 6 hours |

### How a vote adds time

A vote for the bot on [top.gg](https://top.gg/bot/893494390142697493/vote) gives the server **1 hour** of voice time for the day, instead of 30 minutes. The vote counts when it was made in the last 24 hours, by someone who is in the bot's voice channel, or by the person who runs the command. The vote of someone who is not there does not count.

### What happens near the end

* **5 minutes before the end**: the bot posts a message in the text channel, and says the same sentence out loud in the voice channel. On a free server without a vote, the message is: *This server has 5 minutes of free voice time left today. Vote for the bot on top.gg to keep going up to 1 hour. With Premium, voice time is unlimited.*
* **At the end**: the reading and the transcription stop. On a free server without a vote, the message says that the free voice time is over for today, and that a vote on top.gg keeps it going up to 1 hour. The counter starts again at midnight UTC.
* **Recording**: a recording is paused, and nothing is lost. It starts again as soon as someone in the voice channel votes for the bot, if the vote adds time, from 30 minutes to 1 hour. Without a vote within 30 minutes, the recording stops, it is saved, and the bot sends the link.
* Once the hour from a vote is used up, nothing starts again that day, except on Premium.

### Recording limit on Premium

On Premium, the voice time is unlimited, but a server can record **6 hours a day**. When this limit is reached, the recording stops and is saved, and the message says when the counter starts again. The limit keeps the storage under control.

### `/limits`

Run `/limits` to see the voice time of your server. The answer is posted in the channel and shows:

* the voice time used today, and the time left, with a gauge of ten squares and the percentage for example *Voice time today: 12 minutes of 30 minutes*;
* when the counter starts again;
* what the plans give: 30 minutes a day on a free server, 1 hour with a vote on top.gg, and unlimited voice time with Premium, with 6 hours of recording a day.

On a Premium server, the answer shows that the voice time is unlimited, and how much recording time has been used today.

{% hint style="info" %}
The limits are the same for every server of the bot, and they are not configurable from the dashboard.
{% endhint %}

### Who can use the features

The voice features do not need a vote from the member who uses them. They work on every server, within the daily voice time of the server.

| Feature | What it needs |
| --- | --- |
| `/tts say`, `/tts start`, TTS channels | Voice time of the server |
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
| Your **voice** in the recordings (`/record`) where you speak | 24 hours. 7 days on a premium server. |
| Your **notes** in the recordings | As long as the recording that holds them. |
| Your **settings** (language, notifications, voice, preferences) | Until you change them or delete your account. |
| **`/ai setup`** (administrators) | The messages written to the assistant are sent to an AI provider to answer, and are not kept once the conversation ends. |
| **Texts and voice sent to AI providers** | To translate, read aloud and transcribe, the text or the audio is sent to AI providers through OpenRouter. They do not keep the text or the audio once it is processed, except a request their safety filters flag as abusive. They do not train on it. No Discord ID is sent. See [Security and privacy](../security.md#who-can-read-the-data). |
| **Invitation tracking** (only on servers that turned it on) | Which invitation you came with, who created it, and when you joined and left. Kept as long as the bot is on the server (the administrators may choose a shorter period), and erased when the bot leaves the server. |

The rest of what the bot handles:

* **Transcriptions** (`/transcribe`, live transcription): the text is posted in the text channel of the transcription. The bot does not store it in its database. The lines of the live transcription are kept in memory while the transcription runs only (see [Live transcription: Privacy](live-transcription.md#privacy)).
* **Voice time**: the bot keeps the voice time used by each server, for [`/limits`](#daily-limits). These counts are per server, not per member.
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
