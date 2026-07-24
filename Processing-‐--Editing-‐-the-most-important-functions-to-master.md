# The Multi-Zone selector Zone

<img width="865" height="774" alt="multizoneselect" src="https://github.com/user-attachments/assets/8197149c-f1a0-4715-9e46-adf2d396fd08" />

The input port is an audio where you connect your sources and the output are :
1 - audio, the same as input no modification.
2 - zones that means time coordinates of your track defined by you
3 - the whole duration of the track
In order to select zones you select with your mouse when you defined that way a specific time zone then you click on the « add zone » button, you can select as many zone as you want.

This node is useful when you want to :
* cut zones
* add external sounds at a particular moment of the track

## Examples
<img width="812" height="426" alt="zonemask" src="https://github.com/user-attachments/assets/438462cf-0ed2-42b8-873f-e58d054be107" />


A zone has been selected, the component zone mask cut the zone. You can see that in the second graphic.
The zone mask component has a option, it's removing the selected zones or it can keep them only.


<img width="783" height="415" alt="zonemask2" src="https://github.com/user-attachments/assets/dcc2cb79-208b-4da2-9989-cfe542011910" />


If you want to put a sound on the zones, the use the Place sound on zones component as below :

<img width="798" height="458" alt="placesound on zone" src="https://github.com/user-attachments/assets/4bf99ba2-95ee-4357-b728-1fb5b3e68483" />

If you want to select a single zone, apply on it an effect then replace it exactly where it was on the track. You will use these nodes this way :
<img width="944" height="472" alt="insert_zone" src="https://github.com/user-attachments/assets/62662e98-f8e1-453e-b9d0-44ae032130e2" />

The extract zone, extract only one zone with two parameters : start point, duration, then we apply a tremolo effect and the reinsert zone will take the modified part and insert it into the start track at the same position it was extracted. (beware the modified zone sound should be the same length than the duration of the extracted zone.

# Mixer component
<img width="1128" height="840" alt="mixer" src="https://github.com/user-attachments/assets/3be8b5fe-7d1c-4575-a49d-be07af13440c" />

This component collects as many inputs as desired and positions different tracks one on top of the other.

# Add silence

If you want a track to begin at a certain point just add silence before with the component « add silence ».

<img width="1263" height="829" alt="add silence" src="https://github.com/user-attachments/assets/0e474bd1-84db-44a9-8d93-65136954d471" />

An other solution is to calibrate one track on the length of the other with the « **Track aligner** » component.
<img width="793" height="536" alt="image" src="https://github.com/user-attachments/assets/4c0b9df9-2a52-4032-8fdb-fa2472d01434" />

# Audio join

The audio join component places a second track directly after the first.

<img width="526" height="436" alt="image" src="https://github.com/user-attachments/assets/369c1880-e8e0-4bb2-be50-fc3c5ef25573" />


