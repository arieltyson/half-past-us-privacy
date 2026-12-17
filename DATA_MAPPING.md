# Half Past Us Data Mapping

Every kind of data the app uses, where it is stored and whether it leaves the device. This file matches the App Store privacy declaration: **Data Not Collected**.

| Data | Purpose | Stored | Leaves the device | Who can read it |
| --- | --- | --- | --- | --- |
| Event times, busy or free, cancelled or declined | Working out when you're busy | Not stored | No | You |
| Event titles, places, guests and notes | Not used | Not stored | No | Not applicable |
| Busy times for the next 14 days | Finding shared free time | On your devices, and in encrypted iCloud fields once you share | To the couple's iCloud space | You and your partner |
| Your name and time zone | Labelling your bar | On your devices, and in encrypted iCloud fields once you share | To the couple's iCloud space | You and your partner |
| A break or time to yourself | Correcting your calendar | On your devices, and in encrypted iCloud fields once you share | To the couple's iCloud space | You and your partner, whose app shows only Free or Busy |
| Which calendars count, and your usual hours | Working out when you're busy | On the device you set them on | No | You |
| A random device number | Knowing which device keeps your schedule | On your devices, and in encrypted iCloud fields once you share | To the couple's iCloud space | You and your partner |

## Frameworks that process data

- **EventKit** reads calendars on the device.
- **CloudKit** shares one zone with two records between two people.
- **UserNotifications** schedules notifications on the device.
- **WidgetKit** and **App Intents** show the same information in widgets and Shortcuts.

No third-party code is included.
