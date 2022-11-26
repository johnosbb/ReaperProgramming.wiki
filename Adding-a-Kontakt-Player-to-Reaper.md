# Adding a Kontakt Player instance to Reaper DAW


## Reference

[Based on this youtube video](https://www.youtube.com/watch?v=DRifz2r92QE)

## Procedure

Add an instance of the kontakt player to a new track.


In project settings go to the advanced tab and select: Allow feedback in routing. This will allow us to send and receive signals to that track.

![image](https://user-images.githubusercontent.com/12407183/204086797-8a611fb1-6a69-46c8-b383-1dcbeb135f90.png)


Right click on the kontakt track and select: Build 16 channels of routing to this track.

![image](https://user-images.githubusercontent.com/12407183/204086769-a784eafc-b1d7-43de-b507-1164ac0583b9.png)



This will give us 16 channels which will have midi routing to the parent kontakt track.

It might be advisable to change the track layout so that the routing button is shown. This can be done with the options menu by selecting Track Layout as shown below. (i like the B option)

![image](https://user-images.githubusercontent.com/12407183/204087046-ea28b862-95e3-42f7-94ff-b0c14b2a36dc.png)

After adding the tracks we will notice that the master send is unchecked for each of the 16 tracks.

![image](https://user-images.githubusercontent.com/12407183/204087143-53a02b79-6b9c-4c1a-b8c5-bb5a7ef3390b.png)

We need to check this and enable it for each track.

We can, at this point, delete any tracks we do not require.

We now begin to add instruments from the kontakt dialog.

![image](https://user-images.githubusercontent.com/12407183/204085678-a2aae48a-8d4e-4531-a142-a6ad70ff02ec.png)


This arrangement will route the audio and midi from the individual instrument tracks through the master track. If we do not want that then we can route the output independently through their own channels.

Select the Master track and disable master-send
![image](https://user-images.githubusercontent.com/12407183/204104255-ecd06a6e-7ef2-4300-a7de-2b4135906bf1.png)

In the Kontakt player select the option to display outputs

![image](https://user-images.githubusercontent.com/12407183/204104295-8d9bbb58-5cec-4dba-91a8-d72965827b62.png)

In the outputs section, select the batch function to "Clear output section and create one individual channel for each loaded instrument"

![image](https://user-images.githubusercontent.com/12407183/204104363-da57525d-965e-4f9e-8ca0-21bf46607199.png)

We can now drag from the "Route" icon on the master to the first instrument track "Combi Textural"

![image](https://user-images.githubusercontent.com/12407183/204104539-5712a2b4-0203-409a-8836-63eb63c62395.png)

Repeat this for the second track, dragging again from the Master to the instrument track, but this time select a new stereo source for 3/4

![image](https://user-images.githubusercontent.com/12407183/204104741-75de162e-b3a8-4fd4-bee0-b0c6cef52e3e.png)

Continue this process for the other instruments

![image](https://user-images.githubusercontent.com/12407183/204105051-784ac740-79b1-484d-827b-d16c6a926161.png)


We can also edit the routing for an individual instrument directly by select the appropriate send and receives

![image](https://user-images.githubusercontent.com/12407183/204105924-a4839a50-f1b6-4f07-a1f8-4905a3645a6d.png)












