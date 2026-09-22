# The Multi-Zone selector Zone

<img width="829" height="483" alt="image" src="https://github.com/user-attachments/assets/cdeca0f4-3df8-4671-8ceb-f98926c5c03a" />


The input port is an audio where you connect your sources and the output are :
1 - audio, the same as input no modification.
2 - zones that means time coordinates of your track defined by you
3 - the whole duration of the track
In order to select zones you select with your mouse when you defined that way a specific time zone then you click on the « add zone » button, you can select as many zone as you want.

This node is useful when you want to :
* cut zones
* add external sounds at a particular moment of the track

## Examples
<img width="998" height="385" alt="image" src="https://github.com/user-attachments/assets/6d07417a-20b3-43f0-bac4-4c0d5c6aed4d" />



A zone has been selected, the component zone mask cut the zone. You can see that in the second graphic.
The zone mask component has a option, it's removing the selected zones or it can keep them only.


<img width="1004" height="358" alt="image" src="https://github.com/user-attachments/assets/a51d9e15-75f2-48d2-a484-bc3844a4a0aa" />

This component performs almost the same function as Zone Mask; however, instead of just muting the selected areas and preserving the track length, it cuts them out.
<img width="737" height="513" alt="image" src="https://github.com/user-attachments/assets/ec43f751-f93a-4d67-bdba-a8192d937711" />


If you want to put a sound on the zones, the use the Place sound on zones component as below :

<img width="774" height="558" alt="image" src="https://github.com/user-attachments/assets/53a0d151-6d2e-4cc0-8e65-81d0012c7728" />


If you want to select a single zone, apply on it an effect then replace it exactly where it was on the track. You will use these nodes this way :
<img width="731" height="333" alt="image" src="https://github.com/user-attachments/assets/6855ff85-ba41-4b90-a57b-3e0e2f06eb40" />

The extract zone, extract only one zone with two parameters : start point, duration, then we apply a tremolo effect and the reinsert zone will take the modified part and insert it into the start track at the same position it was extracted. (beware the modified zone sound should be the same length than the duration of the extracted zone.

# Mixer component
<img width="688" height="505" alt="image" src="https://github.com/user-attachments/assets/d756430b-ef85-4560-bce9-8cd8744d6051" />

This component collects as many inputs as desired and positions different tracks one on top of the other.

# Add silence

If you want a track to begin at a certain point just add silence before with the component « add silence ».

<img width="656" height="414" alt="image" src="https://github.com/user-attachments/assets/02b5e027-0eca-4c56-96e5-c9ef6c6bf273" />


An other solution is to calibrate one track on the length of the other with the « **Track aligner** » component.
<img width="936" height="399" alt="image" src="https://github.com/user-attachments/assets/116c69de-e2b1-4056-a067-6a39353d3d7c" />

# Audio join

The audio join component places a second track directly after the first.

<img width="528" height="442" alt="image" src="https://github.com/user-attachments/assets/6ce52582-1bdc-4115-b3b7-79039d69c6b1" />


# The Montage component 
provides an 16-track basic mixer.

<img width="690" height="844" alt="image" src="https://github.com/user-attachments/assets/62891e9a-e4bb-4a35-b50d-8a75ec3f69cc" />


