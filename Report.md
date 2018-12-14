# Overview
Using Verilog, we designed and implemented a digital synthesizer on an Altera DE2-115 FPGA board.  It is capable of playing two-note chords, switching between two instruments, enabling a metronome with varying speeds, playing a pre-loaded demo track, and displaying the keys being pressed.  It was created by Mason Parrish and Tom Wei for the final project of ECE287 at Miami University.

[Link to video demonstration](https://youtu.be/1Hn8yY4zGQA)


# Background
To complete our project, we needed to understand how to control several peripheral device and ports on the DE2-115:
## Control
To make the synth easier to play and use, we wanted to control it with a PS/2 keyboard.  This involved understanding and implementing the PS/2 protocol.  This is a two-wire serial communication protocol, meaning the signal from the keyboard is not sent all at once but rather a data signal varying from high to low over time is interpreted on a clock.  
## Display
We wanted out keyboard to be capable of a few things aside from just playing sounds, one of which was an interface displayed on a monitor through the VGA port.  To do this, we needed to understand how the VGA works.  This image from timetoexplore.net illustrates the system.
![](https://timetoexplore.net/s/vga640x480.jpg)
The VGA is designed to essentially aim at a specific pixel and paint it with analog values from red, green, and blue.  The hsync signal tells the monitor when it's reached the end of a row, and stops it from 'painting' while the monitor readjusts its 'gun' back to the first column of the next row.  At the bottom of the screen, when the last pixel has been painted, 


 


















# Citations
To set up the clock and various signals to control the VGA output(hsync, h front porch, h back porch etc, we referenced this page.
https://timetoexplore.net/blog/video-timings-vga-720p-1080p
