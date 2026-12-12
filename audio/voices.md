---
description: The voice that reads the messages, the voice of each member in a session, the voice a member chooses on a Premium server, and the voice catalogue.
---

# Voices

The bot reads text with a **voice**, taken from the **catalogue** of the speech service. The server sets the **order** of the voices on the dashboard. In a session, each member gets a different voice of that order. On a **Premium** server, a member can also choose their own voice with `/tts voice`.

* Commands and limits of the voice features: [Voice (TTS and transcription)](voice.md).
* Step-by-step examples: [Voice guides](voice-guides.md).

## Access

| Feature | Free | With a vote | Premium |
| --- | --- | --- | --- |
| Standard voices, Emily and Ethan | Yes | Yes | Yes |
| Premium voices, the 20 voices of the catalogue | No. A message read in a session or in a TTS channel takes the standard voices. | Yes, for 24 hours after a vote | Yes |
| Your own voice (`/tts voice`) | No | No | Yes |

The voices need no vote to be used. The voice features use the **daily voice time** of the server, see [Limits and privacy](limits-and-privacy.md#voice-limits-by-plan).

### Premium voices and votes

* On a free server, the voices given in a session and the default voice come from the standard voices. With `/tts say voice:<name>`, naming a Premium voice shows a message that says so, and nothing is read.
* A vote counts for 24 hours, see [How a vote works](limits-and-privacy.md#how-a-vote-works). During that time, all the voices of the server's order are used.

{% hint style="info" %}
The voices come from the speech service. When the service does not answer, the last catalogue known is used, and the list of voices may be out of date for the moment.
{% endhint %}

## The voice catalogue

* The voices come from the speech service: the bot does not keep its own list. A voice has a name, a gender and the list of the languages it speaks.
* The text to speech reads **14 languages**: English, French, Spanish, Portuguese, Russian, German, Chinese, Korean, Italian, Japanese, Polish, Ukrainian, Turkish and Thai.
* **All the voices of the catalogue are multilingual**: each voice reads the languages above, and may keep a slight accent outside its own language.
* **Standard voices** are free on every server: **Emily**, a female voice, and **Ethan**, a male voice. A vote or Premium unlocks the other voices of the catalogue.
* A text in a language that has no voice on the service is read with the **speech service's default voice** for that language.
* A server can **switch off** voices and change their **order**, on the dashboard page [Text to speech](../website/dashboard/tts-channels.md#voices) (tab *Settings*, card *Voices*). The first voice of the list is the **default voice**, used by `/tts say` and the TTS rules, and by the messages of the bot itself. At least one voice must stay enabled. A new order applies from the next message, even in a session that is running.

## Voices in a session

When a session starts (`/tts start`), the bot gives **each member of the voice channel a different voice**, so that the listeners can tell who is talking:

1. the first free voice of the server's order;
2. when every voice is taken, the voices are given in turn.

A member keeps the same voice while they stay in the channel. The voice is freed when they leave. The setting **Different voice for each member** in the *Settings* tab (on by default) controls this: when it is off, every message is read with the default voice of the server.

When the order of the voices is changed on the dashboard, the voices given in a running session are given again from the next message.

## Your own voice (`/tts voice`, Premium)

On a Premium server, each member can choose the voice that reads their messages, among all the voices of the server:

* `/tts voice voice:<name>` chooses it: *Your voice is now {voice}.* It is used in sessions and in TTS channels, instead of the voice given by the order.
* `/tts voice` without option says which voice you have.
* `/tts voice reset:True` removes your choice: you get an automatic voice again.

Without Premium, the command answers *Premium needed. To choose your own voice, Premium must be active on this server.* and changes nothing. A vote is not enough. A voice chosen earlier is kept, and used again as soon as the server has Premium.

The server can turn this off with the switch **Members can choose their voice** (tab *Settings* of the [Text to speech](../website/dashboard/tts-channels.md) page, on by default), or limit it with the permission **Choose a voice**.

## Voice of a single message (`/tts say`)

`/tts say` has an optional `voice` option, for this message only. The voice is chosen in this order:

1. the `voice` given in the command (the autocompletion lists the voices of the server; the name is not case sensitive);
2. on a Premium server, **your own voice** (`/tts voice`);
3. the **default voice of the server**.

A voice that does not exist on the server, or that is switched off, is refused: *This voice does not exist on this server, or it is switched off.*

## Who can do what

The settings of the voice features are on the dashboard page [Text to speech](../website/dashboard/tts-channels.md): the *Settings* tab, and the *Permissions* tab. Members with the *Manage Server* permission are always allowed.

## Limits

* **Reading**: it uses the daily voice time of the server. A message is read for 60 seconds at most on a free server, and for up to 2 minutes with Premium. See [Voice](voice.md) for the other limits.
* **Cooldowns**: the voice commands have a short cooldown.

## Related

* [Voice (TTS and transcription)](voice.md): the commands and the limits.
* [Voice guides](voice-guides.md): step-by-step examples.
* [Premium](../premium/premium.md): what changes on a premium server or with a Premium offer.
