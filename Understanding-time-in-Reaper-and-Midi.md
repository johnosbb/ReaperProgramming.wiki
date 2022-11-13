# Time and Note Position in Reaper

- The basic unit of measure in Reaper is the PPQ (Pulse Per Quarter Note). The default value for PPQ in reaper is 960, but this value can be adjusted in the preferences. The PPQ values returned by many of the Reaper functions always refer to the start of the take. The take itself is an object in the media item (container). And to make it even more complex, the take can have an offset in regards to the item. The reaper cursor uses project time which is the time (in micro seconds) associated with the cursor's position on the track. If you want to compare a note position (PPQ) with the cursor position, you have to convert values back and forth with reaper.MIDI_GetProjTimeFromPPQPos() and MIDI_GetPPQPosFromProjTime().

## Useful Discussion Links

- [Is PPQ relative to the start of the project or the start of a take?](https://forum.cockos.com/archive/index.php/t-260079.html)
- [Calculate absolute time from ppq](https://www.midi.org/forum/4452-calculate-absolute-time-from-ppq-and-ticks)
- [Converting ticks to playback seconds](https://askcodes.net/questions/converting-midi-ticks-to-actual-playback-seconds)
- [Timing in Midi Files](https://sites.uci.edu/camp2014/2014/05/19/timing-in-midi-files/)
- [Rea Tempo in PPQ](https://forum.cockos.com/showthread.php?t=177381)
- [Time in Midi Files](https://mido.readthedocs.io/en/latest/midi_files.html)
- [BPM and PPQ](http://www.harmoniccycle.com/hc/music-25-MIDI-BPM-PPQ.htm)



The abbreviation PPQ always references a quarter note regardless of the time signature. The abbreviation BPM references the time signature. In most discussions about music, a beat is related to the denominator of a time signature. e.g. 1 beat on 4/4 timeline is a 1/4 note while 1 beat on a 6/8 time line is a dotted 1/8th note.

## Calculating ticks per minute
- BPM x PPQ = ticks/minute 
- (quarter notes per minute) x (ticks per quarter note) = ticks per minute (where quarter notes per minute is usuually BPM and ticks per quarter note is PPQ)
- Ticks Per Second = BPM x PPQ/ 60
- ticks/microsecond = ticks per minute/60,000


## Calculating PPQ from QN

Notes PPQ = Note QN Position * PPQ Reference for the take, for example, 0 * 960, or .5 * 960. Note: The actual PPQ of a note may be at an offset from the start of the track and this can vary in a track that has been edited or has had notes moved.

![timescales_120](https://user-images.githubusercontent.com/12407183/194516426-51a70b1b-fe76-4067-986f-ab978e43f78b.png)

If we changed the tempo to 60 BPM we would get the following:

![timescales_60](https://user-images.githubusercontent.com/12407183/194516704-df2a0968-0922-4edc-9d6b-d74c9f6ea9e8.png)

With the default PPQ value of 960 we can determine the length in PPQ of other note values:

| Note | Value in PPQ |
|------|--------------|
| Whole Note | 3840       |
| 1/2 Note | 1920         |
| 1/4 Note | 960          |
| 1/8 Note   |  480       |
| 1/16 Note  |  240       |
| 1/32 Note  |  120       |
| 1/64 Note  |  60        |
| 1/128 Note  |  30        |

## Example in Reaper


### Four Quarter Notes

![image](https://user-images.githubusercontent.com/12407183/192115372-6047bd50-0052-466d-89c4-b1f1631ea2bb.png)
*Image showing four quarter notes.*

The second track is a duplicate of the first but the take is shifted forward in the project time scale
The start and end ppq for both tracks are identical because the position in ppq are relative to the start of the take:

```txt
Tempo: 120.0 bpm, Time Signature: 4/4 Ticks Per Minute: 115200.0 Ticks Per Micro Second: 1.92
1 Start: 0.0 End: 960.0 projectTimeStart: 0.0 projectTimeEnd: 0.5 projectTimeQNStart: 0.0 projectTimeQNEnd: 1.0 Measure Start PPQ: 0.0 Measure End PPQ: 3840.0 duration: 960.0
2 Start: 960.0 End: 1920.0 projectTimeStart: 0.5 projectTimeEnd: 1.0 projectTimeQNStart: 1.0 projectTimeQNEnd: 2.0 Measure Start PPQ: 0.0 Measure End PPQ: 3840.0 duration: 960.0
3 Start: 1920.0 End: 2880.0 projectTimeStart: 1.0 projectTimeEnd: 1.5 projectTimeQNStart: 2.0 projectTimeQNEnd: 3.0 Measure Start PPQ: 0.0 Measure End PPQ: 3840.0 duration: 960.0
4 Start: 2880.0 End: 3840.0 projectTimeStart: 1.5 projectTimeEnd: 2.0 projectTimeQNStart: 3.0 projectTimeQNEnd: 4.0 Measure Start PPQ: 0.0 Measure End PPQ: 3840.0 duration: 960.0
```

However, the project time has shifted

```txt
Tempo: 120.0 bpm, Time Signature: 4/4 Ticks Per Minute: 115200.0 Ticks Per Micro Second: 1.92
1 Start: 0.0 End: 960.0 projectTimeStart: 0.12 projectTimeEnd: 0.62 projectTimeQNStart: 0.24 projectTimeQNEnd: 1.24 Measure Start PPQ: -237.29 Measure End PPQ: 3602.7 duration: 960.0
2 Start: 960.0 End: 1920.0 projectTimeStart: 0.62 projectTimeEnd: 1.12 projectTimeQNStart: 1.24 projectTimeQNEnd: 2.24 Measure Start PPQ: -237.29 Measure End PPQ: 3602.7 duration: 960.0
3 Start: 1920.0 End: 2880.0 projectTimeStart: 1.12 projectTimeEnd: 1.62 projectTimeQNStart: 2.24 projectTimeQNEnd: 3.24 Measure Start PPQ: -237.29 Measure End PPQ: 3602.7 duration: 960.0
4 Start: 2880.0 End: 3840.0 projectTimeStart: 1.62 projectTimeEnd: 2.12 projectTimeQNStart: 3.24 projectTimeQNEnd: 4.24 Measure Start PPQ: -237.29 Measure End PPQ: 7442.7 duration: 960.0
```

If we shift the notes in the second track forward by 1/16th note and keep the take referenced to the start of the project we get the following

![image](https://user-images.githubusercontent.com/12407183/192115710-7eadc62f-29d2-4bbd-9bb6-816982d4e199.png)



```txt
Tempo: 120.0 bpm, Time Signature: 4/4 Ticks Per Minute: 115200.0 Ticks Per Micro Second: 1.92
1 Start: 240.0 End: 1200.0 projectTimeStart: 0.12 projectTimeEnd: 0.62 projectTimeQNStart: 0.25 projectTimeQNEnd: 1.25 Measure Start PPQ: 0.0 Measure End PPQ: 3840.0 duration: 960.0
2 Start: 1200.0 End: 2160.0 projectTimeStart: 0.62 projectTimeEnd: 1.12 projectTimeQNStart: 1.25 projectTimeQNEnd: 2.25 Measure Start PPQ: 0.0 Measure End PPQ: 3840.0 duration: 960.0
3 Start: 2160.0 End: 3120.0 projectTimeStart: 1.12 projectTimeEnd: 1.62 projectTimeQNStart: 2.25 projectTimeQNEnd: 3.25 Measure Start PPQ: 0.0 Measure End PPQ: 3840.0 duration: 960.0
4 Start: 3120.0 End: 4080.0 projectTimeStart: 1.62 projectTimeEnd: 2.12 projectTimeQNStart: 3.25 projectTimeQNEnd: 4.25 Measure Start PPQ: 0.0 Measure End PPQ: 7680.0 duration: 960.0
```
Now we can compare tracks again in the notes view in reaper

![image](https://user-images.githubusercontent.com/12407183/192115636-01b23cc5-ee46-4318-93b2-5d2f76f980bc.png)

![image](https://user-images.githubusercontent.com/12407183/192115708-c2f26777-203f-4dfc-ac28-8e6540a5d86e.png)

### Two Measures of Four Quarter Notes

![image](https://user-images.githubusercontent.com/12407183/192137337-5ba3eebb-bde5-4882-a23a-00da9f2c87e4.png)

```txt
Number of notes: 8 
Tempo: 120.0 bpm, Time Signature: 4/4 Ticks Per Minute: 115200.0 Ticks Per Micro Second: 1.92
1 Start: 0.0 End: 960.0 projectTimeStart: 0.0 projectTimeEnd: 0.5 projectTimeQNStart: 0.0 projectTimeQNEnd: 1.0 Measure Start PPQ: 0.0 Measure End PPQ: 3840.0 duration: 960.0
2 Start: 960.0 End: 1920.0 projectTimeStart: 0.5 projectTimeEnd: 1.0 projectTimeQNStart: 1.0 projectTimeQNEnd: 2.0 Measure Start PPQ: 0.0 Measure End PPQ: 3840.0 duration: 960.0
3 Start: 1920.0 End: 2880.0 projectTimeStart: 1.0 projectTimeEnd: 1.5 projectTimeQNStart: 2.0 projectTimeQNEnd: 3.0 Measure Start PPQ: 0.0 Measure End PPQ: 3840.0 duration: 960.0
4 Start: 2880.0 End: 3840.0 projectTimeStart: 1.5 projectTimeEnd: 2.0 projectTimeQNStart: 3.0 projectTimeQNEnd: 4.0 Measure Start PPQ: 0.0 Measure End PPQ: 3840.0 duration: 960.0
5 Start: 3840.0 End: 4800.0 projectTimeStart: 2.0 projectTimeEnd: 2.5 projectTimeQNStart: 4.0 projectTimeQNEnd: 5.0 Measure Start PPQ: 3840.0 Measure End PPQ: 7680.0 duration: 960.0
6 Start: 4800.0 End: 5760.0 projectTimeStart: 2.5 projectTimeEnd: 3.0 projectTimeQNStart: 5.0 projectTimeQNEnd: 6.0 Measure Start PPQ: 3840.0 Measure End PPQ: 7680.0 duration: 960.0
7 Start: 5760.0 End: 6720.0 projectTimeStart: 3.0 projectTimeEnd: 3.5 projectTimeQNStart: 6.0 projectTimeQNEnd: 7.0 Measure Start PPQ: 3840.0 Measure End PPQ: 7680.0 duration: 960.0
8 Start: 6720.0 End: 7680.0 projectTimeStart: 3.5 projectTimeEnd: 4.0 projectTimeQNStart: 7.0 projectTimeQNEnd: 8.0 Measure Start PPQ: 3840.0 Measure End PPQ: 7680.0 duration: 960.0

```

