I have a range of battery powered sensors, all Z-Wave so far, that report their battery level (or report something they claim to be their battery level).

This is a set of automations that will generate alerts when the battery gets to 25%, 10%, and then 5% (if it makes it that far). The notification includes the battery type, except for the ones that have built in batteries (the [Sensative strips](https://www.stripsbysensative.com)) where it just tells me to buy a replacement.

* [Front door](https://github.com/DubhAd/Home-AssistantConfig/blob/master/automation/battery_front_door.yaml)
* [Garage door (bike)](https://github.com/DubhAd/Home-AssistantConfig/blob/master/automation/battery_garage_door_closed_bike.yaml)
* [Garage door (car)](https://github.com/DubhAd/Home-AssistantConfig/blob/master/automation/battery_garage_door_closed_car.yaml)
* [Living room multisensor](https://github.com/DubhAd/Home-AssistantConfig/blob/master/automation/battery_livingroom_multi.yaml)
* [Patio door](https://github.com/DubhAd/Home-AssistantConfig/blob/master/automation/battery_patio_door_left.yaml)
* [Remote](https://github.com/DubhAd/Home-AssistantConfig/blob/master/automation/battery_remote.yaml)
* [Utility door sensor](https://github.com/DubhAd/Home-AssistantConfig/blob/master/automation/battery_utility_door.yaml)