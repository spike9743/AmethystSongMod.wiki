To start making music with amethyst blocks, start by typing this command:

/amethystsong new

Now you have created an empty song. This can be viewed by pressing the keybinding to open the Song Editor menu, which is defaulted to "M".



If you want to add notes to this song, this can be done by typing this command:

/amethystsong get {songNubmer} add {notes}

If you wanted song 1 to be “Mary Had A Little Lamb” in the key of C, you would type this command.

/amethystsong get 1 add "E1,D1,C1,D1,E1,E1,E1,D1,D1,D1,E1,G1,G1,E1,D1,C1,D1,E1,E1,E1,E1,D1,D1,E1,D1,C1"

However, that is a lot of typing. There is another way that allows you to create longer songs at a faster rate. Be aware that this method might be difficult without knowledge of music and music notation software.

For this example, I will use MuseScore. MuseScore is a music software that allows you to create sheet music digital sheet music.
If you want to use already existing music, look at public domain sheet music. This can be downloaded without MuseScore pro.

For this example, I will be using Beethoven’s Fur Elise. Here is a link: https://musescore.com/classicman/fur-elise. Download the song and open it MuseScore. We will only be looking at the most famous part of this piece (AKA measures 1-22).

The way minecraft works only allows for a two octave range. So, we have to make the melody of Fur Elise fit within C0 to C2. Looking at the main melody in the treble clef, we see the highest note is F5, and the lowest note is C4 (technically the highest note is E6 but we don’t really need the E6 to communicate the melody). Since we want to leave room for the bass clef (in case we want to do a duet), we should transpose it so that the F5 becomes a C2.

F down to C is a perfect fourth, which is 5 half steps. Fur Elise is in A minor, so taking it down a perfect fourth would leave us in E minor, which has one sharp. I would suggest changing the key signature before transposing, because sometimes if you don’t, you will get unnecessary double-sharps and flats. We can transpose down to E minor by selecting the desired part of the melody and then pressing the down arrow 5 times. Our screen should now look like this.



However, you may notice that our highest note is now a C5, which will not fit in Minecraft’s range of C0-C2. So, we selected the region again and press “Ctrl + down” 3 times, which will transpose the region down 3 octaves.




 Then click File > Export. You should then see a screen something like this:



Click the “Export To” dropdown box and change it to “MusicXML”. Then, in the “MusicXML file type” dropdown box select “Uncompressed *.musicxml”. Export this to the MusicXMLs folder in the AmethystSongMusicXMLConverter directory. 

I DONT KNOW HOW THIS PART IS GONNA WORK YET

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

Now place down a command block to and it to a song!
