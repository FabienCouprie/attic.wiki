As we can make conversion from image to sound with Pixeltone and Sound drawing component, it seemed natural to build a small Text to image component. But there was no ready made onnx model to fit the architecture of the software. So we had to compress and old model. Don't expect too much of this component. Its goal is only to have another method to generate sound. You can download the model here : https://github.com/FabienCouprie/attic/releases/download/v3.0.0/sdxs-512-texte-image.zip

In order to run the component you have to unzip it under the directory of the software here : 

"\Attic\resources\oonx\sdxs-512-texte-image"

Beware of the nested directory, inside the directory the structure must be exactly : 

<img width="104" height="85" alt="image" src="https://github.com/user-attachments/assets/c5a72576-f1a1-44b3-bd25-c323de8552f8" />

Then remove the .zip. The component is now ready to execute.
