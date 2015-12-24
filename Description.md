### Project Description
This uses the mighty NAudio library by Mark Heath - I have embedded this into the console app so there are no dll dependencies, my code is in Program.cs

### Usage
run in a command shell "NSox.exe -rec | NSox.exe -play" this will record, stream through stdout, then pipe into stdin and play.

### Features
MP3, G722 encoding, conversion, tone tests etc. near full sox (linux) command-line compatibility, partial functionality under mono in linux  e.g. you can pipe this over tcp $ arecord -q -D hw -c 2 -f S16_LE -r 44100 | sox -q --buffer 17 -c 2 -b 16 -r 44100 -e signed -t raw - -c 1 -r 4000 -t raw - | mono NSox.exe -convert -g722 -br 48000
