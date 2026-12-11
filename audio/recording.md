---
description: Record the audio of a voice channel with /record, one encrypted track per speaker, with notes, downloads, transcription and the limits of each plan.
---

# Voice recording

The bot can record a voice channel: it joins the channel, keeps the voice of each speaker on **its own track**, and keeps a **mix** of the whole channel. The recording is encrypted while it is kept, and the member who started it gets a link to listen to and download it.

* Recording a server's voice channels is set up on the dashboard: [Voice recording](../website/dashboard/voice-recording.md).
* The recordings of a member are listed and played on the website: [My recordings](../website/recordings.md).
* Speech to text and text to speech of the same channels: [Voice (TTS and transcription)](voice.md).
* Something does not work: see [Troubleshooting](#troubleshooting) below and [Voice troubleshooting](voice-troubleshooting.md).

{% hint style="warning" %}
Recording a voice channel means recording people. Only record when everyone in the channel agrees, and tell them. The bot warns the channel when a recording starts and each time someone joins (see [Announcement and consent](#announcement-and-consent)).
{% endhint %}

## Access

Recording uses the **daily voice time** of the server, like reading aloud and transcription: 1 hour 30 minutes a day on a free server, 3 hours on a day when someone has voted for the bot on [top.gg](https://top.gg/bot/893494390142697493/vote), and unlimited on Premium, where a server can record 6 hours a day. The rule depends on the feature:

| Feature | Who can use it |
| --- | --- |
| `/record start` | Everyone, within the daily voice time of the server. The member must also be allowed to record (see [Who can start a recording](#who-can-start-a-recording)). |
| `/record start continuous:True` | Premium server only. |
| [Automatic recording](#automatic-recording) | Premium server only. Set on the dashboard. |
| `/record stop` | The member who started the recording, *Manage Server* or *Move Members*. See [Stopping](#stopping). |
| `/record test`, `/record list`, `/record note`, `/record transcribe`, `/record transcribe-cancel` | No vote needed. See [Notes](#notes) and [Transcription](#transcription-of-a-recording) for their own rules. |

When the daily voice time of the server is used up, `/record start` is refused until the counter starts again at midnight UTC. A vote on top.gg gives 3 h for the day.

### Who can start a recording

By default **everyone** can run `/record start`. The dashboard can limit it to some roles and members (*Only the roles and members below*). Members with *Manage Server* can always start a recording.

## Permissions

The bot needs these permissions. See also [Permissions](../permissions.md).

| Where | Permission | Used for |
| --- | --- | --- |
| Voice channel | **Connect** (required) | Joining the channel to record it. Stage channels cannot be recorded. |
| Voice channel | **View Channel**, **Speak** | `/record test` checks them. |
| Text channel of the command | **Send Messages** and **Embed Links** | The recording panel is an embed. Without them the recording does not start. |
| Server | **Change Nickname** | The bot's nickname shows *Recording...* while it records. Without it, the nickname does not change (a warning in `/record test`). |

## Commands

| Command | Description |
| --- | --- |
| `/record start [continuous]` | Start recording the voice channel you are in. The bot joins it, and the panel is posted in the text channel where the command was run. `continuous` keeps the recording going when the channel is empty (premium, see [Stopping](#stopping)). |
| `/record stop` | Stop the recording of the server. The link is sent in private messages to the member who started it. The Stop button of the panel does the same. |
| `/record test` | Checks that a recording will work in your channel, without starting one. One line per check, posted in the channel. |
| `/record list` | Your recent recordings on this server (10 at most), with their status, duration, tracks and a link to each one. Only you see the answer. Only the finished or interrupted recordings that have not expired are listed. |
| `/record note message` | Add a timestamped note to the running recording. See [Notes](#notes). |
| `/record transcribe [recording]` | Start the transcription of one of your recordings on this server. Without `recording`, your latest one is used. See [Transcription](#transcription-of-a-recording). |
| `/record transcribe-cancel` | Cancel your running transcription on this server. |

The automatic recording has no command: it is set on the dashboard, see [Automatic recording](#automatic-recording).

## What is recorded

* **One track per speaker**: the voice of each person who speaks, on one common clock, so the tracks line up. A track has silence where its speaker is quiet.
* **A mix** of the channel: everyone in one file.
* The **bots** are not recorded.
* The **voice of the bot** (text to speech) is not recorded, unless the server chose *Record the bot's voice* on the [dashboard](../website/dashboard/voice-recording.md). When it is on, it is a track of its own. The announcements of the recording itself are never recorded.
* Members who **opted out** are not recorded. See [Opt-out](#opt-out).

Each track and the mix are stored as Ogg Opus, at about 64 kb/s, the bitrate of a Discord voice channel. Recordings made before the switch to Opus are stored as FLAC.

## Announcement and consent

When a recording starts, the bot:

1. posts the **recording panel** in the text channel. It says *Recording in progress*, shows the consent line (*Stay only if you agree: arrivals and departures are announced here.*), and lists the last arrivals and departures, with the time;
2. says out loud, in the voice channel, that the audio of the channel is being recorded;
3. when a member joins the channel while it is recorded, posts a welcome line in the text channel and says it out loud. The same member is welcomed again at most once a minute.

The panel has two buttons: **Stop recording** (same rules as `/record stop`) and **Add a note**. Its last line is a link to **My recordings**. When the recording ends, the panel changes to *Recording finished* or *Recording interrupted*, with the duration and the number of tracks.

### Opt-out

A member who does not want to be recorded can turn on **Do not record me (opt-out)** on the website, on the Account page, in the **Privacy** section (see [Limits and privacy](limits-and-privacy.md#privacy-opt-outs)). From then on:

* the bot does not record the member's voice;
* the audio of that member already kept in a recording in progress is removed;
* the recordings already made are not changed by the switch. To remove them, use **Delete my data** on the same page: it removes the member's voice from the recordings where they speak, and deletes the recordings they started.

While the bot cannot read a member's choice (a temporary database problem), it does not record that member's voice either.

## Starting and stopping

### Starting

1. Join a voice channel (not a stage channel).
2. In a text channel where the bot can write, run `/record start`. Run `/record test` first if you want to check everything.
3. The bot joins your channel, the panel appears, and it answers *🔴 Recording started. The panel in the text channel shows its status.* That answer is posted in the channel.

The command can be used once every 5 seconds per member. Only one recording runs per server at a time.

Possible refusals:

| Message | Meaning |
| --- | --- |
| *Join a voice channel first (stage channels cannot be recorded).* | You are not in a voice channel, or it is a stage channel. |
| *A recording is already running on this server.* | Stop the running one first. |
| *The bot is busy on this server (another voice channel, or a transcription). Try again later.* | The bot is already serving another feature in another channel. |
| *The bot is already in another voice channel of this server. Join that channel to use it.* | The bot is in a channel where someone is served. Join it, or wait. |
| *Recording is disabled on this server.* | The server switched recording off on the dashboard. |
| *Keeping the recording when the channel is empty is a premium feature.* | `continuous` needs a premium server. |
| *Voice time used up (title)* | The voice time of the server is over for today. See [Limits](#limits). A vote on top.gg gives 3 h for the day. |
| *Recording needs a text channel to post its announcement ...* | The bot cannot send messages and embeds in the channel where you ran the command. |

### Stopping

A recording ends for one of these reasons. The panel and the channel say which one.

| Reason | When |
| --- | --- |
| Stopped by a member | `/record stop` or the Stop button, by the member who started it, *Manage Server* or *Move Members*. |
| Nobody left in the channel | A recording that is not `continuous` stops when the channel stays empty for the delay of the server (**30 seconds** by default, see [Leave the voice channel](../website/dashboard/overview.md#leave-the-voice-channel)), then the bot leaves. |
| Maximum length | **24 hours** at most, for any recording. The warning is posted 5 minutes before the end. |
| Daily time used up | The server reached its daily voice time, or the 6 hours of recording of a Premium server. On a free server the recording is paused, not stopped: it starts again when a vote adds time, and stops after 30 minutes without one. The warning is posted 5 minutes before the end. |
| The bot left the channel | The bot was disconnected from the voice channel. |
| Error | The recording could not go on. |
| The bot restarted | The recording is saved with what had been recorded, as **interrupted**. At most about 10 seconds of audio are lost. |

A `continuous` recording, a Premium feature, keeps going while the channel is empty, until the maximum length or the daily limit is reached.

## Notes

A note is a short text placed at the current moment of the recording. It helps to find the moment you want later.

* Add one with `/record note message` (200 characters at most), or with the **Add a note** button of the panel.
* Who can add a note: the member who started the recording, the members of the recorded channel, and members with *Manage Server*.
* A member waits a few seconds between two notes. A recording holds 200 notes at most.
* The notes are shown on the recording's page on the website, where a click jumps to that moment. They can also be downloaded in the ZIP (see [Downloads and export](#downloads-and-export)).

## Recordings, links and retention

When a recording is saved, the bot sends a **private message** to the member who started it, with the link to the recording's page on the website. If the member's private messages are closed, no link is sent: the member finds the recording with `/record list`, or on the [My recordings](../website/recordings.md) page.

| | Free server, or with a vote | Premium server |
| --- | --- | --- |
| Kept for | **7 days** | **30 days** |

The retention is decided when the recording starts, from the server's plan at that moment. When it ends, the files are deleted, and the recording shows as *Expired*. A recording that could not be saved (*Failed*) has no file to download: its encrypted blocks are deleted after 7 days.

Transcriptions are deleted with the audio they come from.

## Downloads and export

On the website, the page of a recording offers:

* **Listen and download**, track by track, and the mix. Choose the download format above the tracks (see below).
* **Download all (ZIP)**: one file per track and the mix, plus `notes.txt` (the notes with their time) and `labels.txt` (labels for Audacity: *File > Import > Labels*).
* **Export as video**: an MP4 that reproduces the call, with a tile per person, a border around the person who speaks, and the audio of the mix. The mix must be 2 hours or less. Only one export runs per server at a time.
* **Transcription**, with the exports TXT, SRT, VTT and JSON.

The download formats are **FLAC**, **M4A** (AAC, 128 kb/s), **MP3** (192 kb/s), **OGG** (Opus, 96 kb/s) and **WAV** (uncompressed). The default is set on the [dashboard](../website/dashboard/voice-recording.md#recording) of the server, and FLAC is used when none is set.

The audio of every format comes from the stored file, which is Ogg Opus at about 64 kb/s. Its quality is therefore the quality of the stored file, not of the original voice: a FLAC or WAV download of a recording is a faithful copy of that file, not a lossless capture of the call.

## Transcription of a recording

A recording can be turned into text, one speaker at a time, merged by time.

* Start it with `/record transcribe` (your latest finished recording on the server, or the one you pick in the list), or with the **Transcribe** button on the recording's page on the website.
* You must be the member who started the recording. The recording must be finished or interrupted, and not expired. A track longer than **4 hours** cannot be transcribed.
* The spoken language is **detected automatically**. Each speaker is named after their track.
* The progress is shown on the website. The bot sends a **private message** when the transcription is ready or has failed.
* Cancel it with `/record transcribe-cancel`, or with the **Cancel** button on the website.
* The server can switch transcription off for its recordings: *Allow transcription of recordings* on the [dashboard](../website/dashboard/voice-recording.md#recording).

A server can ask for a number of transcriptions, counted in a sliding window. The window depends on the plan of the server **when the recording started**. A transcription is one request for one recording, whatever its length. One that failed or was cancelled is not counted:

| | Free, or with a vote | Premium |
| --- | --- | --- |
| Transcriptions per server | 1 every **30 days**, and 1 more per vote given to the server (3 more at most) | **6** every **24 hours** |

Only one transcription of a member runs at a time.

## Automatic recording

*Premium only.* The bot starts a recording by itself when members join a voice channel, and posts the same panel and announcements as `/record start`. It is set on the [dashboard](../website/dashboard/voice-recording.md#automatic-recording), where you choose:

* the **watched voice channels** (none chosen: every voice channel of the server);
* the **minimum number of members** (bots excluded) needed to start, from 1 to 25;
* the **trigger roles**: a member with one of these roles starts the recording alone, whatever the minimum;
* the **panel channel**: where the panel is posted (the first text channel the bot can write in, by default).

The check runs about 2 seconds after the last arrival or departure in the channel. The recording starts on behalf of a member who is allowed to start one (trigger role first). If nobody is allowed, nothing starts. An automatic recording stops **30 seconds after the channel is empty**, like a normal one.

## Limits

| | Free, or with a vote | Premium |
| --- | --- | --- |
| Voice time per server, per day | **1 h 30**, or **3 h** on a day with a vote. The recording uses it. | **Unlimited** |
| Recording time per server, per day | Included in the voice time | **6 hours** |
| Length of one recording | 24 hours at most | 24 hours at most |
| `continuous` (keep recording when the channel is empty) | No | Yes |
| Automatic recording | No | Yes |
| Retention of a recording | 7 days | 30 days |
| Transcriptions per server | 1 every 30 days, 1 more per vote | 6 every 24 hours |
| Start | Within the daily voice time | Always |

* The **daily voice time** counts the time the bot is in a voice channel of the server with someone in it, for reading aloud, transcription and recording together. It starts again at **midnight UTC**.
* A warning is posted in the text channel, and said out loud, 5 minutes before the end.
* On a free server, a recording is paused when the voice time is used up, and it starts again as soon as a vote adds time. Without a vote within 30 minutes, it stops and is saved.
* On Premium, the voice time is unlimited, but one server can record 6 hours a day. When that limit is reached, the recording stops and is saved.
* `/limits` shows the voice time used, the time left and the time of the next reset. See [Limits and privacy](limits-and-privacy.md#voice-limits-by-plan).
* Premium removes the time limit and raises the retention of the recordings. See [Premium](../premium/premium.md).

## Test before recording

`/record test` runs the checks without starting anything, and answers with one line per check:

* you are in a voice channel, and the bot can see, join and speak in it;
* the bot can write and send embeds in this text channel;
* the bot can change its nickname (a warning only);
* recording is on for the server and its service is configured;
* no recording is running;
* the voice announcements (text to speech) are loaded (a warning only);
* your role may start a recording;
* the voice time left today, and the daily recording time left on Premium.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The command is refused with the message that the voice time is over for today | The daily voice time of the server is used up. A vote on top.gg gives 3 h for the day, and Premium makes it unlimited. |
| *Recording needs a text channel ...* | Give the bot **Send Messages** and **Embed Links** in the channel where you run the command. |
| *The bot could not join the voice channel.* | Give the bot **Connect** in that channel, then try again. |
| No link in private messages | Your private messages are closed. Use `/record list`. |
| The recording stopped with *the recording time of the day is used up* | The Premium server's daily recording time is used. It starts again at midnight UTC. |
| The recording says *interrupted* | The bot restarted during the recording. The part recorded before the restart was saved. |
| The bot's name does not show *Recording...* | Give it **Change Nickname**. |
| A member's voice is missing | The member opted out, or their choice could not be read. See [Opt-out](#opt-out). |
| The bot is still in the voice channel after a recording could not start | Use `/disconnect` (see [Voice](voice.md#connecting-and-leaving)). |

For the messages of the other voice features, see [Voice troubleshooting](voice-troubleshooting.md).

## Related

* [Voice recording on the dashboard](../website/dashboard/voice-recording.md): settings, defaults and automatic recording.
* [My recordings](../website/recordings.md): listening, downloads, transcriptions and privacy on the website.
* [Voice (TTS and transcription)](voice.md): the other voice features.
* [Premium](../premium/premium.md): what changes on a premium server.
* [Security and privacy](../security.md): how the bot keeps your data.
