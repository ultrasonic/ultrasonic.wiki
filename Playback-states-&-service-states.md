* **Service running**: Service is running, but startForeground was not called. 
* **Service as Foreground**: Service is running, startForeground was called, Notification is shown
* **stopForeground**: If we exit foreground, we can specify a flag, whether to remove, or to detach the notification. <br>If detached, the notification will stay, even when the service has been de-foregrounded
* **registerMediaButtonReceiver**: With the newer architecture this is only possible if we have a service




| Condition                        | Playback State | Service running | Service has notification | Service as Foreground | stop Foreground()                           | register MediaButtonReceiver          |
|----------------------------------|----------------|-----------------|--------------------------|-----------------------|--------------------------------------------|--------------------------------------|
| App starts, no resumable track   | STOPPED        | ?               | ✗                        | ✗                     | ✗                                          | Only possible if service is running. |
| App starts, with resumable track | PAUSED         | ✓               | ✓                        | ?                     | ✗                                          | ✓                                    |
| Active playing                   | PLAYING        | ✓               | ✓                        | ✓                     | ✗                                          | ✓                                    |
| Paused by the user               | PAUSED         | ✓               | ✓                        | ?                     | stopForeground(DETACH)                     | ✓                                    |
| Playback has finished / idle     | STOPPED        | ?               | ?                        | ?                     | stopForeground() or stopForeground(DETACH) | Only possible if service is running. |
|                                  |                |                 |                          |                       |                                            |                                      |