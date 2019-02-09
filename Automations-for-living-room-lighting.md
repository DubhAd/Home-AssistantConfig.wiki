The living room lighting is driven primarily by the following automations:

_Things changed the block that was here is out of date_

The following devices are used:

* Three switches (`switch.table_light`, `switch.tv_light`, `switch.cabinet_light`)
* One multi-sensor (`sensor.living_room_*`)
* The state of the TV (`media_player.samsung_tv_remote`, `media_player.cast_living_room_tv`, `device_tracker.livingroom_chromecast`)
* The state of the Sonos (`media_player.living_room`)

One input_boolean is specific to these automations (`input_boolean.livingroom_lights_auto`), and the following other booleans are used:

* `input_boolean.adults_away` - whether all the adults are away
* `input_boolean.all_away` - whether everybody is away

### Notes

* One input_boolean is key to all lighting automations, `input_boolean.lighting_automations`. This has to be on for the lighting automations to run. This is on by default, and is intended to allow me to easily disable all lighting automations if required.
* There's effectively two main lighting levels here. The light behind the TV will be turned on when the room is dim (between 13 and 21), and then all lights will be on when the room gets dark. 

# Motion controlled

## [lounge_dark_motion](/DubhAd/Home-AssistantConfig/blob/master/automation/lounge_dark_motion.yaml)

When motion is detected, and the light level is below 5, the TV is off, and the table light is off, then turn it on, and turn on the `input_boolean.livingroom_lights_auto` input boolean.

## [lounge_dark_motion](/DubhAd/Home-AssistantConfig/blob/master/automation/table_light_on.yaml)

When there's been no motion for 2 minutes, and the `livingroom_lights_auto` input boolean is on, and the table light is on, turn it and the `input_boolean.livingroom_lights_auto` input boolean off.