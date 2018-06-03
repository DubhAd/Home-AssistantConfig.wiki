This in part started off helping somebody on Discord with what turned into [this cookbook](https://www.home-assistant.io/cookbook/dim_and_brighten_lights/) entry.

# Remote control

This consists of 8 scripts, and 8 automations, a [Yeelight strip](https://www.yeelight.com/en_US/product/pitaya), and a [Z-Wave remote control](https://nodon.fr/en/nodon/z-wave-octan-remote/).

* `input_number.light_step` - controls the size of the brightness steps between levels
* `input_number.light_step_colour` - controls the size of the colour steps between levels
* `input_number.light_maximum` - sets the maximum brightness
* `input_number.light_minimum` - sets the minimum brightness

## Brighter

* [`automation.master_bedhead_bright`](https://github.com/DubhAd/Home-AssistantConfig/blob/master/automation/master_bedhead_bright.yaml) - starts `script.bedhead_light_bright`
* [`automation.master_bedhead_bright_stop`](https://github.com/DubhAd/Home-AssistantConfig/blob/master/automation/master_bedhead_bright_stop.yaml) - stops both scripts
* [`script.bedhead_light_bright`](https://github.com/DubhAd/Home-AssistantConfig/blob/master/scripts/bedhead_light_bright.yaml) - Gets the current brightness level, adds the step value, and sets the light to that, capping at the maximum brightness level chosen. If the light is below the maximum it then starts the other script
* [`script.bedhead_light_bright_pause`](https://github.com/DubhAd/Home-AssistantConfig/blob/master/scripts/bedhead_light_bright_pause.yaml) - delays for one millisecond, then starts the other script

When the &#9679; button is held down, the remote sends Scene ID 12, triggering the automation the two scripts to loop, increasing the brightness. When the button is released it sends Scene ID 11 which triggers the second automation to stop both scripts.

## Dimmer

* [`automation.master_bedhead_dim`](https://github.com/DubhAd/Home-AssistantConfig/blob/master/automation/master_bedhead_dim.yaml) - starts `script.bedhead_light_dim`
* [`automation.master_bedhead_dim_stop`](https://github.com/DubhAd/Home-AssistantConfig/blob/master/automation/master_bedhead_dim_stop.yaml) - stops both scripts
* [`script.bedhead_light_dim`](https://github.com/DubhAd/Home-AssistantConfig/blob/master/scripts/bedhead_light_dim.yaml) - Gets the current brightness level, subtracts the step value, and sets the light to that, capping at the minimum brightness level chosen. If the light is above the minimum it then starts the other script
* [`script.bedhead_light_dim_pause`](https://github.com/DubhAd/Home-AssistantConfig/blob/master/scripts/bedhead_light_dim_pause.yaml) - delays for one millisecond, then starts the other script

When the &#9675; button is held down, the remote sends Scene ID 32, triggering the automation the two scripts to loop, increasing the brightness. When the button is released it sends Scene ID 31 which triggers the second automation to stop both scripts.

# Other automation