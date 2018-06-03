The living room lighting is driven primarily by the following automations:

* `lounge_dark_motion`
* `table_light_on`
* `dark_tv_on`
* `darker_tv_on`
* `lounge_in_daylight`
* `lounge_in_daylight_2`

They're also controlled by the `bedtime` automation, and the `bedtime_slow_off` script.

The following devices are used:

* Three switches (`table_light`, `tv_light`, `cabinet_light`)
* One multi-sensor (`living_room`)
* The state of a Chromecast (`livingroom_chromecast`)

One input_boolean is specific to these automations (`livingroom_lights_auto`).

<p class='note'>
One input_boolean is key to all lighting automations, `input_boolean.lighting_automations`. This has to be on for the lighting automations to run. This is on by default, and is intended to allow me to easily disable all lighting automations if required.
</p>

{% linkable_title [lounge_dark_motion](/DubhAd/Home-AssistantConfig/blob/master/automation/lounge_dark_motion.yaml) %}

When motion is detected, and the light level is below 5, the TV is off, and the table light is off, then turn it on, and turn on the `livingroom_lights_auto` input boolean.

{% linkable_title [lounge_dark_motion](/DubhAd/Home-AssistantConfig/blob/master/automation/table_light_on.yaml) %}

When there's been no motion for 2 minutes, and the `livingroom_lights_auto` input boolean is on, and the table light is on, turn it and the `livingroom_lights_auto` input boolean off.