About Macro Soundboard

This tool allows you, with the use of programs such as virtual audio cable, to stream an audio file to your Microphone and Headset for use in online games or VoIP.

The software requires [Virtual audio cable 4](http://software.muzychenko.net/eng/vac.htm). While the free version will work, it will play a trial noise every few seconds and is not recommended.

The software also requires [VLC media player by VideoLAN](http://www.videolan.org/vlc/).

Set up tutorial.

**Step 1,** Install VLC media player.

**Step 2,** Install Virtual Audio Cable.

**Step 3,** Open the Virtual Audio Cable control panel, and set the number of cables to 2. Make sure both cables are set too 'Lines' in the connected source lines, keep note of which one is a 'virtual input' and which is a 'virtual mic'.

**Step 4,** Open VLC media player, open Tools > Preferences > Audio, and set the Output module to 'WaveOut audio output' and select the 'virtual input ($1, $64)' line, and click save.

**Step 5,** Copy 'MacroSoundBoard.exe' to your desktop, and open it up. Select the VAC and VLC install directories at the top (Hopefully the program auto-found the VLC directory).

**Step 6,** Select the Real Mic, Virtual Mic, Virtual Input and Real Speakers from the respective drop downs.

![Macro Soundboard Screenshot](http://www.grimrandomer.com/development/images/1stw3u.jpg)

Set up is now complete. You can manually start & stop the audio repeaters with the button at the bottom right. (The audio repeaters will auto run when the program starts if all the config's are set up correctly)

With the program now running you can call the following command from your macro program etc to stream the file.

e.g. C:\Users\....\Desktop\MacroSoundBoard.exe "C:\Users\..\Desktop\soundfile.mp3"




Program Icon provided by http://www.doublejdesign.co.uk/ under 'CC Attribution 4.0'