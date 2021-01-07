 You can set a specific callout audio file for your callout by calling the event "FivePDAudio::RegisterCallout" just after you specify ShortName, CalloutDescription and ResponseCode.

First parameter is "ShortName", second parameter is the audio folder/filename (not case sensitive). 
```csharp
public MyCallout()
{
    this.InitBase(calloutLocation);

    this.ShortName = "My Callout";
    this.CalloutDescription = "This callout is amazing";
    this.ResponseCode = 2;

    // FivePDAudio API calls ... Add this to your callout
    BaseScript.TriggerEvent("FivePDAudio::RegisterCallout", new object[]
    {
        this.ShortName,
        @"CRIMES/CRIME_CIVILIAN_NEEDING_ASSISTANCE_01.ogg"
    });
}
```

You can, of course, randomize the callout audio in your code. This Event is called every time your callout starts, so if you have some randomization the player will get different audio accordingly.
