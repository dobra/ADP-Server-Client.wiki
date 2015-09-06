Welcome to the ADP-Server-Client wiki!
# Short Description
This is the first project in which I use the QT Framework.

The purpose of it is to create a cross platform audio player with Client-Server relationship.
The Server will be the entity which contains all of the audio files, whilst the Clients can take all of the information from the Server(the available audio files, duration, volume, etc.)

The server was created as a console application, while the Client should have an intuitive GUI.

## Current Status
The Communication is working, the Client receives all the available songs from the Server. It can choose one of the received songs and send the Server which song to play.

## Additional Information
I've developed the Project on Linux, and tested the Client on Android and Linux and the Server only on Linux.
For it to properly work on Windows some modifications need to be done.(Perhaps in the future I will do them myself and make a compiler switch for them).

## Next steps
For the moment I would like to make a more pragmatic style of communication and clean the code a bit.
Afterwards I would like to make the GUI more artistic.
