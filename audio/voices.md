---
description: Choose the voice that reads your messages and understand the voice catalogue.
---

# Voices

The bot reads text with a **voice**. A voice is chosen from the **catalogue** of the speech service, either by you (with `/tts voice`) or by the server.

* Commands and limits of the voice features: [Voice (TTS and transcription)](voice.md).
* Step-by-step examples: [Voice guides](voice-guides.md).

## Access

| Feature | Free | With a vote | Premium |
| --- | --- | --- | --- |
| Standard voices, Emily and Ethan (`/tts voice`) | Yes, if the server allows it | Yes, if the server allows it | Yes, if the server allows it |
| Premium voices, the 20 voices of the catalogue (`/tts voice`) | No. The choice is saved, and the bot reads with a standard voice. | Yes, for 24 hours after a vote | Yes, if the server allows it |

`/tts voice` needs no vote. The voice features use the **daily voice time** of the server, see [Limits and privacy](limits-and-privacy.md#voice-limits-by-plan).

### Premium voices and votes

* A Premium voice chosen on a free server is saved. The bot reads with a standard voice until the server has a vote or Premium.
* A vote counts for 24 hours, see [How a vote works](limits-and-privacy.md#how-a-vote-works). When it expires, the members who had a Premium voice get a standard voice again. A message says so once a day.

{% hint style="info" %}
The voices come from the speech service. When the service does not answer, the last catalogue known is used, and the list of voices may be out of date for the moment.
{% endhint %}

## The voice catalogue

* The voices come from the speech service: the bot does not keep its own list. A voice has a name, a gender and the list of the languages it speaks.
* The text to speech reads **14 languages**: English, French, Spanish, Portuguese, Russian, German, Chinese, Korean, Italian, Japanese, Polish, Ukrainian, Turkish and Thai.
* **All the voices of the catalogue are multilingual**: each voice reads the languages above, and may keep a slight accent outside its own language.
* **Standard voices** are free on every server: **Emily**, a female voice, and **Ethan**, a male voice. A vote or Premium unlocks the other voices of the catalogue.
* A text in a language that has no voice on the service is read with the **speech service's default voice** for that language.
* A server can **switch off** voices and change their **order**, on the dashboard page [Text to speech](../website/dashboard/tts-channels.md#voices) (tab *Settings*, card *Voices*). The first voice of the list is the **default voice**, used by `/tts say` and the TTS rules when nobody has chosen one, and by the messages of the bot itself. At least one voice must stay enabled.

## Choose your voice (`/tts voice`)

| Command | What it does |
| --- | --- |
| `/tts voice` | Shows the voice you chose. Without a choice, the message says that you get an automatic voice. |
| `/tts voice voice:<name or id>` | Chooses a voice. The name is not case sensitive. The autocompletion lists the voices you can choose. |
| `/tts voice reset:True` | Removes your choice: you get an automatic voice again. |

* The command works only if the server allows members to choose a voice (**Members can choose their voice** in the *Settings* tab, on by default) and if you have the permission **Choose a voice** (see [Who can do what](#who-can-do-what)).
* In a session started with `/tts start`, your voice is used from your next message, when no one else in the channel has it. Otherwise you keep the voice you have, and your choice is applied the next time you join the channel.
* A voice that does not exist on the server, or that is switched off, is refused: *This voice does not exist on this server, or it is switched off.*

### Voices in a session

When a session starts (`/tts start`) and the server lets members choose their voice, the bot gives **each member of the voice channel a voice of its own**, so that the listeners can tell who is talking:

1. the voice the member chose with `/tts voice`, when it is free and allowed;
2. otherwise the first free voice of the server's order;
3. when every voice is taken, the voices are given in turn.

A member keeps the same voice while they stay in the channel. The voice is freed when they leave.

### Voice of a single message (`/tts say`)

`/tts say` has an optional `voice` option. The voice is chosen in this order:

1. the `voice` given in the command;
2. your voice (`/tts voice`), when it is allowed;
3. the **default voice of the server**.

## Who can do what

The settings of the voice features are on the dashboard page [Text to speech](../website/dashboard/tts-channels.md): the *Settings* tab, and the *Permissions* tab.

| Setting | Default | What it controls |
| --- | --- | --- |
| Members can choose their voice | On | Whether `/tts voice` works on the server |
| Choose a voice (permission) | Everyone | Who can use `/tts voice` (everyone, or a list of roles and members) |

Members with the *Manage Server* permission are always allowed.

## Limits

* **Reading**: it uses the daily voice time of the server. A message is read for 60 seconds at most on a free server, and for up to 2 minutes with Premium. See [Voice](voice.md) for the other limits.
* **Cooldowns**: the voice commands have a short cooldown.

## Related

* [Voice (TTS and transcription)](voice.md): the commands and the limits.
* [Voice guides](voice-guides.md): step-by-step examples.
* [Premium](../premium/premium.md): what changes on a premium server or with a Premium offer.
