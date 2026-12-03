# Prayer Tools

## Prayer times
Prayer times are calculated from your GPS location (via the Aladhan API) and shown on the home screen with the next prayer and a countdown. Your city is resolved from coordinates through `/api/location/reverse`.

## Prayer check-in
Mark each of the five prayers as done, and whether you prayed at the mosque or alone. Check-ins feed your streak, missions, Hasanah and the 14-day prayer consistency chart on [/stats](https://nawaetu.com/stats). During [[Udzur Mode]], prayers are marked excused instead of missed.

## Adzan reminders and push notifications
- Prayer alerts are sent as web push notifications (Firebase Cloud Messaging) at prayer time.
- Streak reminders nudge you to keep your streak going.
- Scheduled jobs (cron-job.org) call `/api/notifications/prayer-alert` and `/api/notifications/streak-reminder`.
- Preferences (which prayers, on/off) are in Settings. Alerts pause automatically during udzur mode.

## Qibla compass
[/qibla](https://nawaetu.com/qibla) uses your device's orientation sensors and location to point toward the Kaaba.

## Hijri date calibration
The Hijri date can be adjusted in Settings to match local moon sighting. See [[Fasting, Ramadan and Hijri Calendar]].
