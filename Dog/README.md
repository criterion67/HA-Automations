# Dog

2 automation(s) in this category.

| Automation | Description |
|---|---|
| Dog call tone | 12 khz tone to call the dogs |
| Dog Water Bowl Monitor & Reminder | Monitors dog water bowl level, sends alerts when empty, and notifies when refilled. Alerts and announcements are sent only between 7 AM and 10 PM.

REFILL RESET FIXED 2027-01-01: the whole automation used to be limited to 7 AM to 10 PM and ran in single mode with a 15 minute delay after the empty alert. A refill during that delay or overnight was ignored, input_boolean.dog_bowl_notification stayed on, and the next empty alert was skipped. The delay is gone, mode is parallel, and the time limit now applies only to the alerts, so a refill resets the flag at any hour. The bowl must read full for 30 seconds to count as refilled, so water sloshing at the probe does not cause repeat alerts. The refilled message is sent only if an empty alert was sent first.

MORNING CHECK ADDED 2027-01-01: at 7:15 AM the empty alert is sent if the bowl is empty and no alert has gone out yet, because a bowl that runs dry between 10 PM and 7 AM sends nothing at the time.

NOTIFY WRAPPER 2026-09-22: every direct notify.mobile_app_* call was replaced by script.notify_alert (or script.notify_clear for clear_notification) with the same message, title, tag, channel, importance, priority, ttl, actions, sticky, persistent, color, image, url and icon values, and target set to watch or bill where the call went to those devices. Delivery behavior is unchanged; channel and importance policy now lives in the shared scripts. |
