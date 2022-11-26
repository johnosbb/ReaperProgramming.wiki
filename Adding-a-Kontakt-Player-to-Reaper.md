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







