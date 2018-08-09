# How to install and run ARDOP under Linux.

1. Download the proper binary from http://www.cantab.net/users/john.wiseman/Downloads/Beta/
    ardopc_64 for the 64 bit, ardopc for the 32 bit, or piardopc for the raspberry pi

2. Make the ardopc executable chmod +x (name of binary)

3. Find audio device with arecord -l  and aplay -l 
    Looking for card number. With mine it says card 1 yours may be different 

4. Run in terminal with ./ardopc 8515 plughw:1,0 plughw:1,0
    If you downloaded ardopc_64 or piardopc replace ardopc with what you downloaded
    8515 is the default port number, if you want a different port you would have to change the number in the pat config
    plughw:1,0 plughw:1,0 is the capture device and the playback device change it to yours

With that running you should be able to connect to ARDOP in the Web GUI or cli 


# Map of ARDOP gateways
Just select ARDOP at the top
https://www.winlink.org/RMSChannels