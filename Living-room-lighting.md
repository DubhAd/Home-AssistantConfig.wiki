The living room lighting is driven primarily by the following automations:

* `automation.lounge_dark_motion`
* `automation.table_light_on`
* `automation.dark_tv_on`
* `automation.darker_tv_on`
* `automation.lounge_in_daylight_2`
* `automation.lounge_in_daylight`

They're also controlled by the `automation.bedtime` automation, and the `script.bedtime_slow_off` script.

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

# Light level controlled

## [lounge_in_daylight_2](/DubhAd/Home-AssistantConfig/blob/master/automation/lounge_in_daylight_2.yaml)

When the light level in the living room is above 20, and the cabinet light has been off for at least 2 minutes (it's directly adjacent to the sensor), the lights have been on for at least a minute, and the sun is rising, turn off the lights with `scene.lounge_lights_off`.

When the living room lights are all turned on, the light level is 23. This is above the threshold of 20 here, and that's why the time checks are in place, to avoid the lights being turned off as soon as they're turned on.

## [lounge_in_daylight](/DubhAd/Home-AssistantConfig/blob/master/automation/lounge_in_daylight.yaml)

This triggers when the light level rises above 30, and again above 75. It requires that the living room lights are on, and either the light level is above 70, or that the sun is rising.

The main lounge lighting (not yet automated, because it's 400W of lighting) raises the light level at the sensor to 69, these checks ensure that if somebody's just turned the main lights on, the other lights aren't then turned off. This avoids the room going dark after those are turned off again.

## [dark_tv_on](/DubhAd/Home-AssistantConfig/blob/master/automation/dark_tv_on.yaml)

This is a bit more complicated. It triggers when either the light level drops below 18 for 5 minutes, the TV turns on (we're tracking three different entities here), the Sonos starts playing, or lighting automations are turned on. It requires that the TV light has been off for at least 5 minutes, that it's during "operational" hours (4 AM to 11 PM), we're home (tracked by two input booleans), that the TV is on, or the Sonos is playing.

There's a time delay on the light level to stop the light turning on just because a cloud passes in front of the sun.

If all of those are met, then the `input_boolean.livingroom_lights_auto` input boolean is turned off, we turn off the `automation.lounge_in_daylight_2` automation, turn on the TV light, and then turn on `automation.lounge_in_daylight_2` ten seconds later.

Why turn off the other automation? Because that *might* cause the light level to spike above the target level in there while the state of the light is still showing as off. If that happens that other automation runs, turning off the lights immediately...

## [darker_tv_on](/DubhAd/Home-AssistantConfig/blob/master/automation/darker_tv_on.yaml)

This is a bit more complicated again, we trigger on the following events:

* The light level is below 13 for 5 minutes, 6 for one minute, or below 1
* The TV turns on (any of the three entities)
* The Sonos starts playing
* Lighting automations are enabled (`input_boolean.lighting_automations` is turned on)

Then we check to see if the following are true:

* The cabinet switch has been off for 5 minutes
* The light level is below 13
* People are home
* The TV is on or the Sonos is playing

If all of those are met, then the `livingroom_lights_auto` input boolean is turned off, we turn off the `automation.lounge_in_daylight_2`, turn on the lights with `scene.lounge_lights_on`, and then turn on the `automation.lounge_in_daylight_2` ten seconds later.