# Events
### LoadSongsEvent
```php
// array of songs loaded without errors from the async folder scan
LoadSongsEvent::getSongs()
// playlist that initially called the async folder scan
LoadSongsEvent::getPlaylistName()
// errors during the async folder scan
LoadSongsEvent::getErrors()