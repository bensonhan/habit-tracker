# Habit Tracker product requirements

Draft for the first iOS release · 19 December 2026

Habit Tracker is the internal name. The public name and branding are open.

## Goal

Make it easy to build a daily routine. Every habit works the same way. Add it, check it off once a day and see how consistently you’ve followed through.

A person who wants to quit added sugar can create “Go without added sugar today” and check it off at the end of the day. Only an explicit check-in counts as completion. The app never asks people to classify their goal.

## Proposed defaults for review

These choices are provisional.

| Decision | Proposed behavior |
| --- | --- |
| Streak reset | Start a new streak today. Keep earlier completions and prevent streaks from spanning the reset. A check-in already recorded today counts as day 1 of the new run. |
| Progress views | Start with the daily list and habit detail. Defer a separate Insights tab for cross-habit trends. |
| Editing | Prevent moving the start date past recorded history. |

Choose the minimum supported iOS version before creating the Xcode targets. The final palette and scope of Settings are also open.

## First release

### Daily list

- Use the current local date as the heading. Keep the list as the home screen without a bottom tab bar.
- Place a floating **+** button at the bottom right for adding a habit. Keep the last check-in clear of the button.
- Put settings, sorting and list customization in a **•••** menu at the top right.
- Default to a single list. Optionally group habits into Morning, Afternoon and Evening. Keep unassigned habits visible under Anytime. Grouping only changes presentation. All habits count toward the same daily progress and can be checked off at any time.
- Give each row an emoji on a softly tinted background, a name, a streak and a trailing completion circle. Tap the name for history.
- Show one list of habits, each with a one-tap check-in and current streak.
- Show how many habits are complete today. Checking off one of three habits shows “1 of 3.”
- Allow quick creation and manual reordering.
- When the list is empty, hide the progress bar and offer “Add your first habit.”

### Create and manage habits

Open the habit form directly. A name is enough to save. Provide a default icon, color and start date of today. Allow any emoji from the iOS keyboard as the icon, including flags, skin tones and combined emoji. Tap the icon to change it later. Allow a custom color and earlier start date.

Each habit has a detail page with current streak, longest streak, total completed days, a monthly calendar and a contribution heatmap. Allow corrections from the calendar. Distinguish dates outside the tracking period, pending days, completed days and missed days without relying on color alone.

Offer edit, reset and delete from detail. Explain the effect before confirming a reset or deletion. A reset preserves past records and personal bests. Deletion removes the habit and its history from the app and widgets.

## Tracking behavior

### Daily routines

- Count at most one completion per habit per local date. A second deliberate tap in the app can undo a check-in.
- Today stays pending until completed or the day ends. If Monday and Tuesday were completed, Wednesday morning shows a streak of 2. Completing Wednesday raises it to 3. Leaving Wednesday empty means Thursday morning shows 0.
- Allow adding or removing past check-ins from the start date through today. In the example above, marking Wednesday complete on Thursday restores the streak to 3 before Thursday's check-in.
- Calculate the longest consecutive run and total unique completed dates across the full history.

### Calendar and data rules

- Use local calendar dates for daily check-ins. Handle midnight, daylight saving changes and travel. Preserve the date originally recorded for each check-in when the device changes time zone.
- Exclude future dates and dates before tracking began from check-ins.
- Refresh statistics after edits and when returning to the app on a different day. Calculate missed days even if the app was closed throughout the gap.

## Widgets

| Surface | What the user sees or does |
| --- | --- |
| Small Home Screen | See one habit’s streak and completion status |
| Medium Home Screen | Review multiple habits and check off daily routines |
| Large Home Screen | See daily progress and recent activity |
| Circular Lock Screen | See daily completion progress |
| Rectangular Lock Screen | See one habit’s name and streak |

Support interactive daily check-ins where available. Repeated completion requests for the same day must leave one completion. Write to the same local store as the app and request a widget refresh after changes. Opening the app after a widget check-in must show the updated state.

## Design references

[Reminders](https://apps.apple.com/us/app/reminders/id1108187841) is the closest reference for the daily checklist, optional sections and overflow menu. [Journal](https://apps.apple.com/us/app/journal/id6447391597) shows how a single floating creation button can keep the main screen simple. Use [Fitness](https://support.apple.com/en-us/guide/iphone/iph4c34a8a95/ios) and [Health](https://support.apple.com/en-us/104997) as references for progress and statistics. Revisit bottom navigation only if the app gains another primary destination.

## Design and implementation

Use native SwiftUI controls, clear type, generous spacing, subtle animation and haptics, and neutral language after missed days. Support light and dark appearance, Dynamic Type and VoiceOver. Make each habit’s status and available actions accessible by name.

Use Swift, SwiftData, an App Group shared store, WidgetKit and App Intents. All core features work offline. No account, backend or third-party dependencies.

## Delivery and verification

Build after each milestone and run the relevant tests.

1. Create the Xcode project, app target and shared storage configuration.
2. Implement persistence and tracking calculations. Cover the worked examples, resets, corrections, midnight, daylight saving transitions and time-zone changes with Swift unit tests.
3. Build the daily list and habit management. Verify that grouping and sorting preserve check-ins and totals. Verify progress with partial and full completion, empty lists and app relaunches.
4. Add detail statistics, calendar and heatmap. Verify that corrections update every view.
5. Add widgets. Verify app-to-widget and widget-to-app updates, repeated taps and deleted habits.
6. Check accessibility, both appearances and offline behavior on the supported iOS versions.

## Later possibilities

Revisit automatic counting and slip logging only if daily check-ins prove awkward for people trying to quit a behavior. The first release has no habit categories, type filters or separate tracking logic for these goals.

Reminders, weekly schedules, reduction goals, Health integration, iCloud sync, Apple Watch, import and export, and monetization remain outside the first release.
