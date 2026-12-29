# Lighting

18 automation(s) in this category.

| Automation | Description |
|---|---|
| Bathroom Lighting Control (Presence + TV v2.3) | Smart bathroom lighting tied to bedroom TV activity and mmWave presence with corrected overnight time handling. The bathroom tablet screen (Kiosk Satellite, light.bathroom_tablet_kiosk_screen) turns on when presence is detected and off when presence clears or the bedroom TV starts playing, replacing the camera motion wake the retired Fully Kiosk app used to provide. |
| Bathroom Mirror: Light Control | Bathroom mirror on/off from the Bathroom Shower Switch (Zooz ZEN72) paddle event entities. Double tap upper paddle turns the mirror on; double tap lower paddle turns it off. Converted from the IOT_Ninja ZEN72 blueprint on 2026-11-25 after Z-Wave JS renamed the scene labels (Scene 001 to Upper Paddle) and the blueprint stopped matching. |
| Bathroom Shower: Light Timer v4.4 | Door open sets 5000 K at 100%. If still open after 1:30, red plus chime plus TTS, then back to 5000 K. After announcement, the next door close starts a 10 minute in shower timer and announces "Shower timer has started". Timer finish shows a brief red reminder, then returns to 5000 K. Light turns off when the door closes for quick in and out, or when you exit and close the door after a timed shower. |
| Bedroom Closet: Light Control | Door sensor turns on/off bedroom closet light. |
| Bedroom Light Control: Rodret Remote | IKEA Rodret remote (IKEA Dimmer 1, ZHA) controls light.bedroom_bedside_lamps_group. On press turns the lamps on, off press turns them off. Holding on or off steps brightness up or down by 20 every 250 ms (max 20 steps); releasing the button restarts the automation, which stops the stepping. Converted from the damru Rodret blueprint on 2026-11-25; the unused double press wait (which delayed every single press) was dropped. Triggers use the remote's IEEE address so they survive a re-pair. |
| Bedroom TV: Control TV Backlighting | TV back lights turn on or off based on power state. |
| Evening Routine (Fully Dynamic Scenes + Verification + Retry Actions) | Executes 10 PM, 11 PM, and 12 AM scenes with dynamic entity verification for locks and lights, retry logic, actionable notifications, and safeguards for jammed/unavailable devices.


NOTIFY WRAPPER 2026-09-22: every direct notify.mobile_app_* call was replaced by script.notify_alert (or script.notify_clear for clear_notification) with the same message, title, tag, channel, importance, priority, ttl, actions, sticky, persistent, color, image, url and icon values, and target set to watch or bill where the call went to those devices. Delivery behavior is unchanged; channel and importance policy now lives in the shared scripts.

STARTUP CATCH-UP 2026-09-24: if Home Assistant starts between 11 PM and 5 AM, the 11 PM Lights-Off scene runs again one minute after startup, with the same verification and retry notification. Outside that window the startup trigger stops immediately. |
| Garage Light Override Control | Manages override mode and direct light control. Single press: enables input_boolean.garage_presence_override and turns on ceiling lights. Double press or physical switch off: disables override, turns off ceiling lights, turns off workbench light (switch.workbench_light), and clears input_boolean.workbench_occupied. |
| Hall Bath Presence Lighting Control v2 | Lighting control based on presence with day and night split. |
| Light Control: Bedroom Inovelli switch | Multi-tap actions for the bedroom Inovelli switch. Single-tap on/off/dim is now handled by a native Zigbee group binding (switch -> Bedroom Downlights group), not by this automation. Double tap: bedside lamps. Triple tap: all bedroom lights (light domain only, area-scoped, deliberately excludes switches/smart plugs). |
| Light Control: Bill's Desk |  |
| Living Room TV - Control TV Backlighting | Turns the combined living room light (light.lr_tv_backlight: TV backlight strip and 9.8 ft entertainment center strip, both on one GL-C-601P Zigbee controller) on and off with the living room onn streaming box (remote.onn_streaming_device_4k_pro). Turn off is retried once after 3 seconds if the light is still on.

Brightness cap: anything set above 80% is pulled back to 80%, because both strips share one 24V 5A 120W supply. The Adaptive Lighting setup 'TV Backlight LR' tops out at 80% as well.

Mode is restart so turning the box back on during the 3 second wait cancels the turn off retry.

CHANGED 2026-12-28: the WiZ strip was replaced by a strip on the TV backlight controller, so light.wiz_led_strip was removed. A brightness cap was added, first at 75%, then set to 80% the same day at Scott's choice (power is on the controller's lever terminals, not the 3A barrel jack). |
| Lutron Aurora: Living Room Floor Lamps v2.5 (Performance Edition) | Ultra-responsive control with true off, daylight toggle, and stabilized dimming. |
| Pantry Door: Light On/Off | This automation controls the pantry light based on the door's status. It turns the light on when the door is opened, turns it off when the door is closed, and automatically turns it off if the door is left open for more than 5 minutes. |
| Philips Tap Dial Switch- Bedroom | Hue Tap Dial 1 (ZHA, bedroom). Dial steps light.bedroom_bedside_lamps_group brightness up or down by the dial's step size. Button 1 toggles the bedside lamps. Buttons 2, 3 and 4 are unassigned (Button 2 doorbell sound removed 2026-11-25 at Scott's request). Converted from the nnmalex Tap Dial blueprint on 2026-11-25; triggers use the dial's IEEE address so they survive a re-pair. |
| Shower Light Switch | Bathroom Shower Switch (Zooz ZEN72) paddle event entities control light.bathroom_shower_downlight. Single press upper paddle turns the downlight on; single press lower paddle turns it off. Double taps on the same paddles are handled by Bathroom Mirror: Light Control. Converted from Z-Wave device triggers (device_id) to event.received on 2026-11-25. |
| Sunroom Lights: Lamp - on/off | When ceiling light wall switch is turned on or off, sunroom lamp will also turn on or off as well. |
| Toothbrush: Mirror Light Control | Turns bathroom mirror light on when toothbrush is running, off when idle. |
