# Error and warning messages

## deprecated

### no connection to objects DB

> no connection to objects DB

What does that mean?

* We don't know yet ...
* but this message can be ignored because it seems that is has no effect on running the adapter.

### Failure code 0002

> "Failure code 0002"

What does that mean?

* Normally this error message is hidden by the output 'reconnecting (`number of retries]`) ...' but sometimes it still appears in the log.
* The message can be ignored because it has no effect on running the adapter once the connection is established.
* **Fixed with version 0.5.9**