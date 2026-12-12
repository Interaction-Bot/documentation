---
description: "The Flags page of the dashboard: let members translate a message with a flag reaction, configure it for the whole server, a category, a channel or a role, and add flags automatically under the messages."
---

# Flags

The **Flags** page is the second page of the **Translation** section of the dashboard. It has two cards:

* **React with a flag**: members translate a message by adding a flag reaction under it. The bot replies under the message with the translation.
* **Automatically added flags**: the bot adds 1 to 5 flags itself under the messages of a channel, so members only have to click one.

<figure><img src="../../.gitbook/assets/flags-page.png" alt="The Flags page"><figcaption><p>The Flags page</p></figcaption></figure>

## Localization

**Translation** > **Flags** in the sidebar, at `/dashboard/{guild}/translation/flags`. The former **Flag translation** and **Flag shortcuts** pages open this page.

## React with a flag

A member adds a flag reaction under a message, for example 🇫🇷 (French), 🇪🇸 (Spanish) or 🇯🇵 (Japanese). The bot replies under this message with the translation into the language of the flag, so everybody can read it. See [Languages and flags](../../translation/languages.md).

{% hint style="success" %}
Flag translation works **without any configuration**, in every channel. The settings below are only needed to change its behaviour, for the whole server or for a category, a channel or a role.
{% endhint %}

Without any configuration, the reply is deleted automatically after the reading time (0.13 second per character, at least 25 seconds).

### Whole server

The **Whole server** card is always there, at the top. Its settings apply in every channel, unless a rule of a category or a channel says something else:

* **Members can translate by reacting with a flag** (switch): on by default.
* **Style of the translation**: how the translation is sent. *Embed* (the default, a card), *Webhook* (with the name and avatar of the author), *Message* (a plain message), *Thread* (a thread under the original message, with three options: *Look in the thread*, *Archive the thread after* and *Show the language*), or *Private message* (sent to the member who reacted; nothing is posted in the channel).
* **How often is it translated?**:
  * **Each time someone reacts** (the default): each flag reaction makes a translation, even if the message was already translated.
  * **Once per message**: only the first flag reaction on a message is translated. The bot remembers the last 1,000 translated messages, in its memory: this list is cleared when the bot restarts.
* **Delete the translation automatically**: the translation is deleted after a time that depends on the length of the message. **Time before deletion, per character** goes from **0.05** to **2** seconds per character (**0.13** by default), with **25 seconds** at least. An example under the slider gives the time for a message of 100 and of 500 characters.
* **Remove the flag reaction after translating**: once the translation is sent, the bot removes the flag that the member added. It needs the *Manage Messages* permission; without it, the translation still works and the flag stays.

### Rules by category, channel and role

A rule changes the settings of a **category** or of a **channel**, or adds flags under the messages of a **role**. The most precise rule applies: the channel, then its category, then the whole server. Threads and forum posts follow their channel.

Each rule is one sentence, for example *In #general: translates once per message, sent as a card, deleted after 0.13 s per character*, or *Messages from @Moderators get 🇬🇧 🇪🇸*. Its switch turns it on or off, and its **⋯** menu has **Edit** and **Delete**.

Click **Add a rule**, then choose **What does the rule apply to?**:

* **Category** or **Channel**: choose the category or the channel, then its settings. They are the same as the ones of the whole server.
* **Role**: choose the role and **1 to 5 flags**. The bot adds these flags under each message from the members who have the role, where flag translation is on, so that the others only have to click one. It needs the *Add Reactions* and *Read Message History* permissions.

A server has up to **20 rules**, or **500** with [Premium](../../premium/premium.md). The rule of the whole server does not count. Click **Add this rule**, then **Save** in the bar at the bottom of the page.

### Example

In #general, the translations should be shown once per message, and disappear by themselves. In #announcements, flags should be disabled. The members of @Staff write in French, and the others should translate them in one click.

* **Channel #general**: **Once per message**, *Delete the translation automatically* on.
* **Channel #announcements**: *Members can translate by reacting with a flag* off.
* **Role @Staff**: flags 🇬🇧 and 🇪🇸.

### Errors

Messages in the popup keep the **Add this rule** button disabled:

* **Pick a channel first.**, **Pick a category first.** or **Pick a role first.**: no target is selected.
* **Pick between 1 and 5 flags.**: a role rule needs flags.
* **This one already has a rule. Edit it instead.**: the channel, category or role already has a rule.
* **The limit of 20 rules is reached.**: delete a rule, or get Premium.

When the save fails, *Saving failed. Your changes are still here: try again.* appears above the list. Nothing has been saved.

## Automatically added flags

The bot adds the flags of a channel under every **new** message written by a member of this channel, so that a member only has to click one of them. The bot does not add flags under the messages of bots.

The card lists the channels that have flags. Each row is a sentence, for example *In #general, the bot adds 🇬🇧 🇫🇷 🇪🇸 under each message*. The **Edit** action of a row changes its flags, and **Remove** deletes them.

### Add a channel

Click **Add a channel**, then choose:

* **Which text channel?**: a text channel of the server. Each channel has only one set of flags.
* **Which flags?** (1 to 5): the flags the bot adds, in this order. The preview shows what members will see.

Click **Add the channel**, then **Save** in the bar at the bottom of the page.

The bot needs the *Add Reactions* and *Read Message History* permissions in the channel. The page reports *One of the channels is not a text channel of this server.* when a channel cannot be used.

## Save

When you have made all your changes, click **Save** in the bar at the bottom of the page. **Cancel** drops them. The bar is shared by the two cards: one bar saves both.

## Premium

| | Free | Premium |
| --- | --- | --- |
| Flag reactions on messages written by bots | Not available: ignored | Available |
| Channels with a flag translation setting | 20 | 500 |

On a server without Premium, a flag added on a message written by a bot does nothing. A reaction added by a bot never triggers a translation, on any server. A server that has more than 20 channels keeps them; the **Add a channel** button of the card then opens the Premium window.

## Tips

* To disable flags in a channel without losing its settings, turn off its switch, then save.
* Use **Once per message** in busy channels: a message is translated once, even when many members add the same flag.
* Use **Delete the translation automatically** in channels where the translations would make the conversation hard to read.
* Flags are not affected by the [exceptions](exceptions.md) of the server.

See also [Flag translation](../../translation/flags.md) for how members use flags, and [Styles and options](../../translation/styles-and-options.md).
