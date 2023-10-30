# Add custom sound in Warhammer: Vermintide 2

## Getting started with Wwise
First we need Wwise. This is what is used by the game for audio design and it plays the role of sound engine.\
We will use the Wwise software to make different containers that will encompass the sound files (in `wav` format) we want to import and describe how they will behave.\
Link to their website: [Audiokinetic](https://www.audiokinetic.com/en/download/)\
![Audiokinetic Download Wwise image](https://i.imgur.com/BbeKnlB.png "Audiokinetic Download Wwise")\
\
You will need an account.\
After making one, They will ask to register the project that will use their product, register one.\
I higly recommend to register a non-commercial project with a project description about learning Wwise and modding for Vermintide 2.\
If you need more than 200 media assets, with that kind of desccription, you could get the unrestricted version. It permits you to ship more than 200 events in Vermintide 2 for one mod.\
![Wwise Project info image](https://i.imgur.com/w4HDBgH.png "Wwise Project info")\
\
Once it is done, download the Audiokinetic Launcher.\
![Download Audiokinetic Launcher image](https://i.imgur.com/FgFoEuc.png "Download Audiokinetic Launcher")\
\
Once you have registered a project with your fresh Wwise account and downloaded the Audiokinetic Launcher, execute the installer: it installs Wwise Launcher that serves as a platform to download the Wwise software we will use all along this guide.\
You will first have to log in.\
![Wwise Launcher Log In image](https://i.imgur.com/OzsduUw.png "Wwise Launcher Log In")\
\
Then, go to the **Wwise** tab on the left and install the `2018.1.11.6987` version. Vermintide uses Wwise v2018.1 so it is recommended to work with the same version.\
![Wwise 2018 image](https://i.imgur.com/QO00d2V.png "Wwise 2018")\
\
Choose any package you think could be helpful and check *Microsoft* as the deployment platform.\
Choose any target directory and continue the installation until it is done.\
When it is done, you can launch it. It will ask you to choose a project or to create one. Give it a name, a location and a platform (*Microsoft - Windows*).\
![Wwise New Project image](https://i.imgur.com/f6UTQgl.png "Wwise New Project")\
\
If you have created a project during the making of your account, you can go on the website to gather the key associated with it and registed your website project with your local Wwise project.\
![Wwise Project License image](https://i.imgur.com/gGJ1Vpx.png "Wwise Project License")


## Preparing our custom sound for Vermintide 2
From there, you will have access to the Wwise software and most of its content. For the most basic thing (adding a new sound to Vermintide 2), we will just need to work with the **Audio**, **Events** and **Soundbanks** tabs on the top left of the software.\
![Wwise Software View image](https://i.imgur.com/WfeZVs1.png "Wwise Software View")\
\
As their names tell, **Audio** is for importing sound files into the project, **Events** is what is used to drive your sounds (make them appear, disappear, use effects when a certain trigger triggers, etc), **Soundbanks** are what are going to contain the sound files and the events that use them and they will be exported as a supported format understood by the game (or nearly, we will have to use a custom exporter).\
![Audio Events SoundBanks image](https://i.imgur.com/Odorhlp.png "Audio Events SoundBanks")\
\
So first, we import a sound file into **Actor-Mixer** Hierarchy and in **Default Work Unit** by right-click on it and *Import Audio Files...* \
![Import Audio Files image](https://i.imgur.com/6FIFgb8.png "Import Audio Files")\
\
A window appears, *Add Files...* to add one or more sound files (in `wav` format).\
![Add Files image](https://i.imgur.com/H5VxU8K.png "Add Files")\
\
When they are all added, click on **Import**.\
![Imported Files image](https://i.imgur.com/KPOdakV.png "Imported Files")\
![Import Files Button image](https://i.imgur.com/bmmqwtx.png "Import Files Button")\
\
The sound file is imported, and if we click on it, we can modify a number of properties. By using space key, we can hear how it sounds.\
![Audio File Property image](https://i.imgur.com/FAEVP05.png "Audio File Property")

Now we add it to a new event.\
So we need to create a new event.\
Go from the **Audio** tab to the **Events** tab on the top left. We add an event in **Events**, **Default Work Unit** with right-click, *New Child* -> *Play*.\
![Add Event image](https://i.imgur.com/w8GYp6G.png "Add Event")\
\
Use a name that you will remember, it will be the name of the event that will be called by the game to play the sound. If you take the exact name of an already existing event in Vermintide, it will overwrite it when imported in the game via your mod.\
Select your new event, change from **Events** tab to **Audio** tab on the top left so we can drag and drop the audio file in the event.\
![Selected Event image](https://i.imgur.com/NDBKuuq.png "Selected Event")\
![Selected Event via Audio tab image](https://i.imgur.com/EvNzp1q.png "Selected Event via Audio tab")\
\
It should look like this: your new event including your audio file.
![Event with audio file image](https://i.imgur.com/gphZmCI.png "Event with audio file")

Now we create a new soundbank.\
Go from the **Audio** tab or the **Events** tab to the **SoundBanks** tab on the top left.\
We add a soundbank in **SoundBanks**, **Default Work Unit** with right-click, *New Child* -> *SoundBank*.\
![Add Soundbank image](https://i.imgur.com/c1tWH98.png "Add Soundbank")\
\
I recommend, at least at the beginning, to use the same name for your soundbank as your event.\
For it to be properly displayed, change the software layout by clicking on **Layouts**, *SoundBank* or just pressing F7.\
![Layout Soundbank image](https://i.imgur.com/1WJBn3n.png "Layout Soundbank")\
\
Expand your new soundbank and check everything under it, including "Default Work Unit".\
Check also *Windows* in **Platforms** and *English(US)* in **Languages**.\
![Platforms and Languages image](https://i.imgur.com/3YV8Uh2.png "Platforms and Languages")\
\
We can finish our soundbank by adding our event.\
It is displayed in the **Event Viewer** on the bottom left of our screen.\
Just drag and drop it in the rectangle window (called *Add - Hierarchy Inclusion*) on the bottom center of the screen, this will add the event to the soundbank.\
![Drag and drop your event in your soundbank image](https://i.imgur.com/wc9reZQ.png "Drag and drop your event in your soundbank")

Before generating the soundbank files that will be included in our mod, we have to prepare a custom environnement that will reformat the soundbank files to be accepted by Vermintide 2.\
For that, you will have to download two executables that will do the job at our place: `wwise_exporter.exe` and `wwise_fix.exe`.
- The first one is available here: [github.com/axeljoly33/wwise_exporter](https://github.com/axeljoly33/wwise_exporter). (Click on the *wwse_exporter.exe* file, then *Download raw file* button on the far right of the page).
- The second one is available here: [gitlab.com/lschwiderski/vt2_wwise_fix](https://gitlab.com/lschwiderski/vt2_wwise_fix/-/packages). (Click on the latest version, on the day of the writing of this guide it is of hash `6321b5f`, and then click on `wwise_fix.exe` to download it)\
\
Download them and put them in a special folder dedicated to Wwise.\
I also recommend that you create a folder in it that will receive all the final generated files. In this example, I created a `Wwise` folder containing the two executables and another folder `results` for receiving generated files from our Wwise project.\
![Wwise folder with executables and results folder image](https://i.imgur.com/cYZ1MI0.png "Wwise folder with executables and results folder")

Now the environment is nearly finished. We will complete and finish it right before generating the files to be included in our mod.\
We go back to where we exit in the Wwise software, at the SoundBank layout.
- Click on *User Settings...* (**Step 1** on the picture), a window appears.
- Check and uncheck options (**Step 2** on the picture).
- Check the post-generation step (**Step 3** on the picture).\
![Soundbanks Settings in 3 steps image](https://i.imgur.com/SV6d0n9.png "Soundbanks Settings in 3 steps")\
\
We want to modify the post-generation pipeline to modify the generated files so that they are usable by our mod.\
Click on the *...* button. A new window appears.\
![Override project post-generation options image](https://i.imgur.com/ur5EW9h.png "Override project post-generation options")\
\
In the *Commands* section, replace the text with the following three lines:
```
"$(WwiseExePath)\CopyStreamedFiles.exe" -info "$(InfoFilePath)" -outputpath "$(SoundBankPath)" -banks "$(SoundBankList)" -languages "$(LanguageList)"
"D:\Wwise\wwise_exporter.exe" $(Platform) "$(SoundBankPath)" "D:\Wwise" "results" "$(SoundBankListAsTextFile)"
"D:\Wwise\wwise_fix.exe" "D:\Wwise\results"
```
Make sure to replace the paths with yours! It should look like this:
![Post-generation step editor image](https://i.imgur.com/Tbt2Vz3.png "Post-generation step editor")\
\
Click on *OK* on both windows to close them.\
Your soundbank should be ready to be generated, and the environment completed.\
Check your soundbank then click on *Generate all* button.\
![Generate all image](https://i.imgur.com/QmYy5Ng.png "Generate all")\
\
If all steps have been followed correctly, you should get a window like that:\
![Generating soundbank completed image](https://i.imgur.com/HPtqFWd.png "Generating soundbank completed")\
\
Close the window and check if you get the following files in your `results` folder.\
![Generated files in results folder image](https://i.imgur.com/O2MWagr.png "Generated files in results folder")


## Custom sound mod
We can now move on to working on your custom sound integration to the game via the mod.\
In your mod folder, create a folder called `wwise` (next to scripts, resource_packages, core, etc).\
![wwise folder in your mod folder image](https://i.imgur.com/VeNFsj5.png "wwise folder in your mod folder")\
\
Move the three files generated by Wwise that are in your `results` folder to this freshly created `wwise` folder.\
Edit your `<mod_name>.package` file at the `\<mod_name>\resource_packages\<mod_name>` path. Add at the end the following block of text:
```
wwise_dep = [
	"wwise/*"
]
```
Your mod will recognize this `wwise` folder as the folder for soundbanks it can pick-up to use in-game, as long as you tell it which one to load and use.\
Now in your lua script file, add the following lines to load the imported soundbank you generated:
```lua
Wwise.load_bank("wwise/test")
```
`test` being the name of the `test.wwise_bank` file, so the name of the soundbank you generated.\
Finally, we can call the following method to trigger our sound event whenever we want:
```lua
WwiseWorld.trigger_event(Wwise.wwise_world(Managers.world:world("level_world")), test)
```
`test` being here the name of the event we created in the Wwise software (not to confuse with the name of the soundbank).\
\
Build you mod, launch the game and trigger your event (using a command, a hook or a function)... you should be able to hear the `wav` file you added at the beginning of this guide!


## What to do now?
- Check Wwise documentation
- Check Wwise tutorials and guides (blog articles, videos, etc)
You will be able to make way more complex and interesting events for your mods.\
\
With good modding skills, and by asking to the [Vermintide Modders Discord](https://discord.gg/GhreNsBugN) community, you should be able to make what you want with ccustom sounds! Enjoy!