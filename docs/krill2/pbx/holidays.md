---
title: PBX | Holidays
description: "Holiday calendar applied by PBXs: creation, editing and deletion."
lang: en-US
prev: /krill2/pbx/cdrs
next: /krill2/pbx/contexts
tags:
- krill2
- module
- pbx
- holidays
---
# PBX | Holidays

**Holidays** are the days on which PBXs apply the **Holidays** destination of their incoming calls. This list is shared by all PBXs and does not depend on the realm; afterwards, each PBX chooses which ones apply to it in its **Holidays** field (see [the PBX page](/krill2/pbx/pbxs.html#main-configuration)).

![Holidays list](/img/krill2/pbx/vue3/holidays.png)

## The list

Each row is a holiday. The columns are **Actions** (pencil to edit and trash can to delete), **ID**, **Day** and **Comment**. The list is sorted by **Day**.

The **Day** column can use these formats:

| Format | Meaning | Example |
| --- | --- | --- |
| `day/month` | A single day, repeated every year. | `25/12` |
| `day/month-day/month` | A date range, repeated every year. | `1/8-15/8` |
| `$easter$` | The movable Easter holiday. The system calculates the date for each year. | `$easter$` |

## Adding a holiday

1. Click **Add new Holiday…**.
2. In **Day**, pick the date with the calendar buttons of the field: the first for a single **day** and the second for a **date range**. Confirm the picker with **Add day** or **Add date range**. The field is not typed by hand when creating.
3. Type the **Comment**, the label that identifies the holiday.
4. Click **Add Holiday**.

The button is only enabled when there is a day and a comment.

### Adding Easter

To add the movable holiday, click **Add Easter** in the creation dialog: it fills the day with `$easter$` and a comment, which you can change. This way you do not have to calculate the date every year. The button is disabled if an `$easter$` holiday already exists.

## Editing a holiday

The pencil in the row opens the **Update Holiday** dialog. Here the **Day** field can be typed, using the format in the table above, and so can the **Comment**. Save with **Update**.

## Deleting holidays

- The trash can in a row deletes that holiday after asking for confirmation.
- To delete several, tick the checkboxes and click **Delete selected…**.

::: danger
Deleting a holiday cannot be undone.
:::

::: tip
Each PBX keeps its own selection in the **Holidays** field. A newly created PBX starts with all the holidays defined at that moment.
:::
