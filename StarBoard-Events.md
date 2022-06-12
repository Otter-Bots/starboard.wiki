## List of custom events on the `starboardEvents` emitter (accessible via `container.starboardEvents`)

// In no particular order \\\

* `starboardMessageReactionAddError` this is the event fired for an error on the MessageReactionAdd listener.
* `starboardUpdateMsg` this is the event fired when a reaction is added or deleted from a message.
* `starboardChannelNull` this is the event fired when a message qualifies for a message but the starboard channel is not set.
* `starboardNewMsg` this is the event fired when a new message needs to be posted to the starboard.
* `starboardMessageReactionAddFinished` this is similar to starboardMessageReactionAddError but it is emmited at the end of the listener run every time.
* `starboardMessageReactionRemoveError` this is the event fired for an error on the MessageReactionRemove listener.
* `starboardRemoveMsg` this is the event fired when a starboard message needs to be deleted

