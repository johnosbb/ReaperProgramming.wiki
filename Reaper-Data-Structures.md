# Data Structure

A Reaper Project consists of Tracks. These can hold different forms of data. 

![reaperTrack](https://user-images.githubusercontent.com/12407183/194526391-37a9fcdc-8d1a-468c-9114-96c060ef53a1.png)

A track can hold a number of items, these could be audio data or midi data.

![reaperItems](https://user-images.githubusercontent.com/12407183/194526539-e634ca57-455b-4ef3-92db-4558c0889ac0.png)

Each item can then hold a number of takes.

![reapertakess](https://user-images.githubusercontent.com/12407183/194526619-5022cbdf-c560-4a53-96bb-fcb5f1bb7345.png)

When we are manipulating data in Reaper we must be able to iterate these containers to target the desired data, so we first select a track, then determine the item of interest and then finally we can focus on a specific take.

# Structure and Project Time

An item and subsequently a track can have multiple points where the time signature and tempo can change. To find out the time signature and tempo for a given item we must find the position of interest on a given item and determine the associated time signature and Tempo.

```lua
 ItemPos = reaper.GetMediaItemInfo_Value(Item, "D_POSITION")  -- The item position in seconds
 TempoID =  reaper.FindTempoTimeSigMarker( 0, ItemPos ) -- Find the Time Signature and Tempo marker for this position
 retval, pos, measure_pos, beat_pos, bpm, timesig_num, timesig_denom, lineartempoOut = reaper.GetTempoTimeSigMarker(0, TempoID) -- Retrieve the time signature and tempo data
```