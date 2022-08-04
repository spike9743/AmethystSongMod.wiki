This page will explain how to make music with in Amethyst Blocks is a semi-automated fashion.

**Warning: This might be difficult without knowledge of music theory and music notation software.**

For this example, I will use [MuseScore](https://musescore.org/en). MuseScore is a music notation software that allows you to create digital sheet music. [Link to browse sheet music on MuseScore](https://musescore.com/sheetmusic)
If you want to use already existing music, look at public domain sheet music. This can be downloaded without MuseScore pro.

I will also be using an application I made called "MusicXMLConverter". It takes in MusicXML files and creates txt files that can be inserted into AmethystSong commands. Go [here](https://github.com/spike9743/AmethystSongMusicXMLConverter) to download the latest release.

For this example, I will be using Beethoven’s Fur Elise. Here is a link: https://musescore.com/classicman/fur-elise. Download the song and open it MuseScore. We will only be looking at the most famous part of this piece (AKA measures 1-22).

Minecraft's music system only allows for a two-octave range. So, we have to make the melody of Fur Elise fit within C0 to C2. Looking at the main melody in the treble clef, we see the highest note is F5, and the lowest note is C4 (technically the highest note is E6 but we don’t really need the E6 to communicate the melody). Since we want to leave room for the bass clef (in case we want to do a duet), we should transpose it down so that the F5 becomes a C2.

F down to C is a perfect fourth, which is 5 half steps. Fur Elise is in A minor, so taking it down a perfect fourth would leave us in E minor, which has one sharp. I would suggest changing the key signature before transposing, because sometimes if you don’t, you will get unnecessary double-sharps and flats (as of now my program does not support double sharps and flats). We can transpose down to E minor by selecting the desired part of the melody and then pressing the down arrow 5 times. Our screen should now look like this.

![image](https://i.imgur.com/3vMAbfE.png)


However, you may notice that our highest note is now a C5, which will not fit in Minecraft’s range of C0-C2. So, we selected the region again and press “Ctrl + down” 3 times, which will transpose the region down 3 octaves.




 Then click File > Export. You should then see a screen something like this:

![Image](https://i.imgur.com/pgy0fLm.png)

Click the “Export To” dropdown box and change it to “MusicXML”. Then, in the “MusicXML file type” dropdown box select “Uncompressed *.musicxml”. Export this to the MusicXMLs folder in the MusicXMLConverter directory. You should be able to find it in Appdata\Roaming\MusicXMLConverter\MusicXMLs if you have installed it.


After the python script is done executing, check the “output” folder for a text file. This will contain the text that can be copypasted into a command. In our case, it will look like this:

"B1,BFLAT1,
B1,BFLAT1,B1,FSHARP1,A1,G1,
E1,G1,B1,E1,
FSHARP1,B1,EFLAT1,FSHARP1,
G1,B1,B1,BFLAT1,
B1,BFLAT1,B1,FSHARP1,A1,G1,
E1,G1,B1,E1,
FSHARP1,A1,G1,FSHARP1”
..and so on.

**You will need to add a quote to the end of the list of notes if you do not copy the entire contents of the outputted .txt file**

As of now, my program does not acknowledge repeat signs so we will have to do a little copy-pasting to remedy that. (I hope to automate this eventually). 

"B1,BFLAT1,
B1,BFLAT1,B1,FSHARP1,A1,G1,
E1,G0,B0,E1,
FSHARP1,B0,EFLAT1,FSHARP1,
G1,B0,B1,BFLAT1,
B1,BFLAT1,B1,FSHARP1,A1,G1,
E1,G0,B0,E1,
FSHARP1,A0,G1,FSHARP1,
E1,

//REPEAT (these are just for show, don't copy these)

B1,BFLAT1,
B1,BFLAT1,B1,FSHARP1,A1,G1,
E1,G0,B0,E1,
FSHARP1,B0,EFLAT1,FSHARP1,
G1,B0,B1,BFLAT1,
B1,BFLAT1,B1,FSHARP1,A1,G1,
E1,G0,B0,E1,
FSHARP1,A0,G1,FSHARP1,
E1,FSHARP1,G1,A1,

B1,D1,C2,B1,
A1,C1,B1,A1,
G1,B0,A1,G1,
FSHARP1,B0,B1,
B1,B1,BFLAT1,
B1,BFLAT1,B1,BFLAT1,
B1,BFLAT1,B1,FSHARP1,A1,G1,
E1,G0,B0,E1,
FSHARP1,B0,EFLAT1,FSHARP1,
G1,B0,B1,BFLAT1,
B1,BFLAT1,B1,FSHARP1,A1,G1,
E1,G0,B0,E1,
FSHARP1,A0,G1,FSHARP1,

//REPEAT

B1,D1,C2,B1,
A1,C1,B1,A1,
G1,B0,A1,G1,
FSHARP1,B0,B1,
B1,B1,BFLAT1,
B1,BFLAT1,B1,BFLAT1,
B1,BFLAT1,B1,FSHARP1,A1,G1,
E1,G0,B0,E1,
FSHARP1,B0,EFLAT1,FSHARP1,
G1,B0,B1,BFLAT1,
B1,BFLAT1,B1,FSHARP1,A1,G1,
E1,G0,B0,E1,
FSHARP1,A0,G1,FSHARP1,

E1"

_Command blocks can be used for entering long strings._

Now place down a command block to and add it to a song! /amethyst get {songNumber goes here} add {list-of-notes-goes-here}

