---
title: Chati
description: Slack conversation analyzer and pending conversations panel.
lang: en-US
prev: null
next: null
sidebar: auto
tags:
- krill2
- module
- chati
- slack
- conversations
---
# Chati

**Chati** analyzes the support team's Slack conversations. It offers two tools:

- the **Conversations Analyzer**, which summarizes the closed conversations of each channel (volume, frequency and duration), and
- the **Conversations side panel**, which is available in every Krill application, separates pending, answered and closed conversations, alerts you to new pending ones and lets you open each one in Slack.

The application opens at `/chati` and appears in the applications menu as **Chati**.

## Conversations Analyzer

The main screen shows one row per Slack channel with its closed conversations. While Chati downloads the conversations (they are fetched in pages) a progress bar is shown; the table completes when it finishes.

| Column | What it shows |
| --- | --- |
| **Channel** | Slack channel name. |
| **Level** | Channel level, from 0 to 4, with a colored tag (**Level 0** grey, 1 green, 2 yellow, 3 orange and 4 red). |
| **Conversations** | Number of closed conversations in the channel. |
| **Monthly convs** | Conversations of the channel per month. |
| **First conv** | Date of the first conversation. |
| **Last conv** | Date of the last conversation. |
| **Avg duration** | Average duration of the conversations. |
| **Total duration** | Sum of the durations. |

- The table is sorted by **Conversations**, highest first, and clicking another column header changes the order. It shows 15 rows per page.
- The **Search...** field in the top bar filters the channels in the table.
- To the left of the field, the time the data was downloaded is shown (**Updated ...**). The **Refresh** button in the bar downloads it again.
- If the download fails, **The conversations could not be loaded** appears with a **Retry** button. If there are no closed conversations, the table shows **No closed conversations found**.

## Channel chart

Click a channel row to open its analysis. The bar charts show two series per period, **Total Conversations** and **Total Minutes**, organized in three tabs:

| Tab | What it shows | Selectors |
| --- | --- | --- |
| **Year** | One bar per year. | None. |
| **Month** | One bar per month of the chosen year. | **Year** |
| **Week** | One bar per week of the chosen month. | **Year** and **Month** |

1. Open the **Year** tab to see all the channel's years.
2. Click a year's bar: the **Month** tab opens with that year selected.
3. Click the bar of a month with conversations: the **Week** tab opens with that month.

You can also switch tabs directly and choose the **Year** and **Month** in the selectors of the top bar. If you open **Month** or **Week** without having chosen a period, the screen asks you to select a year (**Please, select any year in the upper selector**) or a year and a month. The **Month** selector only offers months that have conversations.

In the same bar, the channel selector lets you jump to another channel without going back to the table, and the arrow (**Back to channels**) returns to the analyzer. The chosen tab, year and month are stored in the page address, so copying it shares the same view.

::: tip Channel not found
If the channel in the address is not among the loaded conversations, **Channel ... is not in the loaded conversations** is shown with a button to go back to the channels.
:::

## Conversations side panel

The **Conversations** panel is opened from the message icon button in the top bar, and is available in any Krill application, not only in Chati. It is closed with the **Close** button in its header. The application remembers whether you left it open or closed.

The panel has three tabs, each with a colored counter:

| Tab | What it contains |
| --- | --- |
| **Pending** | Conversations waiting for a reply. This is the tab that opens by default. |
| **Answered** | Conversations the team has already replied to. |
| **Closed** | Closed conversations. |

Each conversation shows the channel, the author of the last message, how long ago it was written (**just now**, **5 min ago**, **2 h ago**, **3 d ago**), the message and the avatars of the participants. In the **Pending** tab, hovering over the message shows its full text. If a tab is empty, it says **No conversations found!**

The panel button carries a red badge with the number of pending conversations. The panel refreshes by itself; if any of the lists cannot be updated, it warns **Some conversations could not be updated** with a **Retry** button.

### Open a conversation in Slack

Click a conversation in the panel. It opens in a new tab: in the Slack app if your Krill installation has the workspace configured, and otherwise in Slack in the browser.

### Alerts for new pending conversations

When new pending conversations appear, or a new message arrives in one of them, Chati alerts you in several ways:

- **Sound.** An alert plays when the Krill window does not have focus.
- **Desktop notification.** With the text `channels: New conversations pending!` (with the first three letters of each channel). The first time, the browser asks for permission to show them.
- **Tab title.** It flashes with the number of pending conversations, for example `(3)`. When none are left pending, the title is restored.

::: warning You must click first for sound to play
Browsers only allow sound after a user interaction. Until you have clicked in the application window, the panel icon appears crossed out (message off) and hovering over it reads **Click on application window to enable sound notifications**. After the first click the icon changes and the message becomes **Sound notifications enabled**.
:::

::: tip Triage mode
Alerts depend on the **Triage** preference (enabled by default). With triage on, the panel refreshes every 30 seconds and raises the alerts; with triage off it refreshes every 5 minutes and does not alert.
:::
