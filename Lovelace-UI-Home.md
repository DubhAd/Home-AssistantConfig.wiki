The new ["home" view](https://github.com/DubhAd/Home-AssistantConfig/blob/live/lovelace/view-home.yaml) makes use of the [Mushroom cards](https://github.com/piitaya/lovelace-mushroom), the [Hourly Weather](https://github.com/decompil3d/lovelace-hourly-weather) card, the [Frigate card](https://github.com/dermotduffy/frigate-hass-card), and a bunch of [Glance cards](https://www.home-assistant.io/lovelace/glance/) wrapped with [Auto-Entities](https://github.com/thomasloven/lovelace-auto-entities).

The aim is to only shows the things that matter.

![Imgur](https://i.imgur.com/6PviDe5.png)

The cards are:

1. Mushroom chips showing where we are, what the weather is, and the state of the alarm
2. The weather forecast
3. The front camera
4. Auto entities showing any:
   1. Alerts
   2. Unavailable entities (currently showing one phone alarm, courtesy of the official Android app)
   3. Active leak sensors
   4. Media players that are playing (currently showing the two TVs and the Sky Q box)
   5. Presence sensors reporting motion/presence
   6. Open exterior doors and windows
   7. _Closed_ interior doors
   8. Lights that are on

Yes, a lot of auto-entity cards. It means cards are only shown when necessary.