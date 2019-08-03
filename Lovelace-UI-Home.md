The new "home" view makes use of the [Glance card](https://www.home-assistant.io/lovelace/glance/), and the [entity filter cards](https://www.home-assistant.io/lovelace/entity-filter/).

The entity filter cards are used to keep a view that's simple, and only shows the things that matter.

![Imgur](https://i.imgur.com/FC05DnJ.png)

The cards are:

1. An entity filter card showing any active alerts (for the garage doors being open)
2. People's locations using the [person sensors](/DubhAd/Home-AssistantConfig/blob/master/sensors/person_person1.yaml)
3. An entity filter card showing rooms that are occupied
4. An entity filter card showing any active motion sensors
5. An entity filter card showing the downstairs doors and windows open
6. An entity filter card showing the upstairs doors and windows open
7. An entity filter card showing the lights (and sockets) that are on
8. A weather card

Yes, a lot of entity filter cards. It means cards are only shown when necessary.