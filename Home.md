Welcome to the attic wiki!


https://github.com/user-attachments/assets/c71b217b-5745-4372-8bed-aada66e05508





This software is a sound processing playground, a sonic lab. It is based on the principle of visual programming, meaning no code is required—users arrange function components on a palette directly by drag and drop. It is intended to blend sound functions that are dispersed among different open source tools and make them communicate. We have now more than 500 different components included in the software. The only rule is to find a way to create something that sounds good to you by arranging and connecting blocks.
Warning : some AI LLM are embarked in the software, this is the reason why it's a kind of heavy around 1G, some others are uploaded from hugging face with the first use of the corresponding components and then will be available on demand. Some are heavy, so just be patient. It's only the first time. It is particularly the case with the Whisper component. You can use the software without them at all.

# Warning 


Regarding AI generators and downloadable assets, they are designed to run on a standard machine with a standard graphics card as well. So do not expect anything extraordinary. 
**But :**
Everything is built to scale up quickly if you have a more powerful machine. Connect a LLM for coding (Claude 5.5 Opus or Kimi 3.1, for example) and have it read the documentation at the root of the project. **Then, ask it to adapt the desired component to your machine to achieve the best possible rendering quality.**

***


setup : 
* [Windows installer](https://github.com/FabienCouprie/attic/releases/download/v5.1.3/Attic-Setup-5.1.3.exe)

* [Linux appimage](https://github.com/FabienCouprie/attic/releases/download/v5.1.3/Attic-5.1.3-x86_64.AppImage) -> right click -> properties -> authorize execution as a program before double click.

Some sounds produced : 
1. [airplane.mp3](https://github.com/user-attachments/files/30341049/airplane.mp3)
1. [waterdrop.mp3](https://github.com/user-attachments/files/30341055/sortie.mp3)
1. [example.mp3](https://github.com/user-attachments/files/30341067/example.mp3)

Models are downloaded independently via the interface for a fully functional application.

<img width="705" height="642" alt="image" src="https://github.com/user-attachments/assets/f11d2d7b-c66c-44d0-9cb6-4ac0a9af8477" />

# Starting 

The best way to learn is to start by doing simple things. For example, drag and drop a sound file or a song onto the palette, then connect a "spaciousness" component to it and listen to the result.

The software is equipped with an interface featuring a semantic layer. Connect your coding LLM to it, ask it questions, and have it generate examples on how to use a node.
In the main menu (the top bar), you have an icon pointing to a repository of workflow examples.

<img width="990" height="40" alt="image" src="https://github.com/user-attachments/assets/6a7c996f-9cdc-44f5-bbd0-a53ae2b5259e" />

____



# What is a component ?

Each component has a specific function, for example, the Music Explorer allows you to add all MP3 files contained in a user-selected directory to a list.

<img width="364" height="333" alt="image" src="https://github.com/user-attachments/assets/6d662bae-2c4d-49ff-a22f-6d230cbef95d" />




At the top of the component, you have 4 icons:
<img width="325" height="78" alt="image" src="https://github.com/user-attachments/assets/79fb0a92-7851-4e14-ae53-cec6fe923970" />

* A green arrow (Run) that activates the function and sends the result to an output port (the green dot at the bottom-right).
* A reset button that returns the component to its starting point.
* A question mark icon that allows you to view the component’s documentation, which is also accessible in the inspector on the right side.
* A red cross icon that allows you to remove the component from the palette.

# User interface

Explore the top menu: these are the generic functions:
<img width="685" height="39" alt="image" src="https://github.com/user-attachments/assets/e2b122f8-5f8f-4b1f-b1c1-27dca40098ba" />

* Save current work
* Import workflow (a bunch of components linked together)
* Export workflow
* Set work directory
* Detach a new window
* If you use MIDI format, you can import SF2 files (sound fonts)
* Switch from dark theme to light theme
* Convert interface to French or English
* Sound bank websites

On the left pannel you have the catalog menu with all the components :

* inputs (mp3,midi,text)
* processing (reverb, change pitch,etc)
* vizualisation (spectrogram, waveform viewer,...)
* outputs (soundtracks, text, image, midi)
* collections (mass conversion mp3 <-> wave)
* meta-components (components made by the user blending native components)
* others (experimental, work in progress)

<img width="264" height="739" alt="image" src="https://github.com/user-attachments/assets/c60a8586-5dee-43ab-869d-0a3d02037d56" />


On the right pannel, the inspector, you can find there the parameters of a component :

<img width="279" height="553" alt="image" src="https://github.com/user-attachments/assets/fb4cd1dc-daaf-4eff-bf34-ce2fdfeba612" />


***

[The node graph softwares](https://en.wikipedia.org/wiki/Node_graph_architecture)
