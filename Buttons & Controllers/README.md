# Buttons & Controllers

3 automation(s) in this category.

| Automation | Description |
|---|---|
| Aqara 6-button remote (updated) | This automation configures actions for the Aqara 6-button remote. Camera streaming uses Google TV Streamer 4K via Cast (media_player.bedroom_tv_chromecast). G6 Pro Doorbell uses medium resolution channel (1440x1920) as the high resolution portrait stream (3024x4096) is not rendered correctly by Chromecast. TTS REMOVED 2026-12-13: the button 4 garage door announcements were removed (they sent tts.speak to a media player, so they never spoke, and Spook flagged them). Garage Door position change notifications v2 already announces garage door changes on the bedroom speaker. |
| Garage Button Control | Controls garage lighting and door using the Aqara Mini Button (Garage Lights Remote) via Zigbee2MQTT. Single press: sets input_boolean.garage_presence_override on (forces V2.3 presence automation to keep lights on). Double press: toggles garage night light. Hold 4+ seconds: toggles garage door. |
| Garage Door Chime |  |
