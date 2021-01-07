 If you want the dispatcher to say anything during your callout, you can call the event "FivePDAudio::DispatchPlay" with a comma separated list of audio files (case sensitive!).
Add this function at any point in your callout as you want.
```csharp
BaseScript.TriggerEvent("FivePDAudio::DispatchPlay", new object[] {
	@"REQUESTING_BACKUP/NEEDS_ASSISTANCE.ogg,CRIMES/CRIME_ARSON_01.ogg"
});
```
The audio will be added to a queue of maximum 3 entries! So if there are already 3 or more "sentences" in the queue, your request will be ignored.