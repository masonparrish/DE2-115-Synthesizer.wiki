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
The VGA is designed to essentially aim at a specific pixel and paint it with analog values from red, green, and blue.  The hsync signal tells the monitor when it's reached the end of a row, and stops it from 'painting' while the monitor readjusts its 'gun' back to the first column of the next row.  At the bottom of the screen, when the last pixel has been painted, the vsync signal tells the VGA to go back to the top.
## Audio
At the heart of the synthesizer is obviously the actual sounds being produced.  To send audio signals out of the Line out port on the DE2-115, we needed to use the onboard audio codec chip.  The chip requires a process to instantiate it before it can operate and then is it utilized by sending serial digital signals according to I2C protocol.  The chip passes the digital signal through a digital-analog-converter and sends the signal to the line-out.

## Tying it together
Finally, with control of the above peripheral devices, we needed a way to tie it together.  A state machine to move around a menu in an easy-to-use manner allowed us to easily let the user turn on or off different features of the synth and integrate all the components together.

# Design
The overall organization of the Quartus project can be a bit scattered, but we intended to keep everything insulated and easier to digest by keeping every module in its own .v file.  The main DE2-115 .v file mostly contains a declaration of all the ports and is where most of the major modules are instantiated.  These include the VGA time generator, the ps2keyboard handler, the audio codec module and the staff module that does most of the work.

## Display
Firstly, to get the timing signals right, we referenced the page mentioned above.  For a 640 x 480 60 fps screen, there are specific values for the VGA clock, front and back porches, and hysch/vsych.  Using these values and the desciption of how to program VGA from the website, we now have a module that generates the VGA_CLK signal, the HSYNC and VSYNC signals, and a register holding which column and row the VGA is currently painting.
We took a different approach to drawing on the screen than most.  Because we wanted to have a menu with words and images, the method of just assigning a color to a rectangular region.  Instead, we drew out menu in a 640 x 480 .jpeg in MS Paint, and used a matlab script to convert the  image into a large (301200 x 1) matrix containing the value of each pixel.  This .txt file with the list of pixel values was loaded into a ROM.  The first design choice we made about the display was that we were only going to use black and white, just like a piano.  This meant that the memory only needed to hold a single bit of information; either the red, green, and blue values are all one, or all zero.  The ROM ran on the same clock as the VGA and on every clock tick, the address register would increase by one until it got to the end of the memory.  This meant that as the VGA moved from one pixel to the next, the ROM would move on to the next address and they were always in sync.  The value from the ROM would be sent to the RGB values for the VGA and in that way we were able to display any black and white image loaded into the memory.
[image of menu]
The next step after the image of the menu was displayed was to be able to select different regions.  Since the image is only black and white, all we had to do was invert the result from the ROM for given zones.  For this we created four registers that held the horizontal and vertical ranges of the 'inversion zones.'  Then we had if states checking if the Xcounter and Ycounter registers given by the vga time generator were in this range, and inverted the signal from the ROM.
![](https://i.postimg.cc/y8QBGXm2/IMG-20181214-122710.jpg)
## Menu Finite State Machine
The menu navigation was controlled by a finite state machine.  The FSM moved from state to state based on inputs from the PS/2 keyboard, and had a separate state for each option on the menu (13 states total).  In each state, the register describing the inversion zone was set to gighlight the appropriate section, certain outout signals such as demoenable or instr_select would be set, or the screen would be changed to a different display.  One thing to note is that this state machine had to be run on a significantly slower clock so it can be interactable on human scales.
## Creating the sounds / chords.
One way to produce notes would be to store a recording of a sound and simply play it back at different speeds to change the pitch, but that would make this a digital keyboard and not a synthesizer.  Instead, we wanted to try to emulate sounds and create them ourselves.  The way we did this was to have a case statement describing a waveform as you walked through it.  The waveform would be different depending on the instrument being used, and the pitched is controlled by selecting a value that affects the speed at which the wavetable is walked through.  While we didn't allow for our user do this, this method would mean you can more easily mix sounds of different instruments into a single waveform, rather than just playing multiple signals at once.  
## Metronome
With the metronome needle, we wanted to stick with the idea of inverting certain pixels to draw white things on black background and vice verso, but we couldn't do what we were doing to highlight the other menu items because the needle isn't rectangular.  To work around this, we loaded more ROMs with .txt files, and these ROMs held the addresses of the screen for each pixel to be inverted in every position of the needle.  In other words, the first ROM's 1st address held the value (640*row + col) of the first pixel in the needle in it's first position.  When the ROM reading out the larger iage reached an addressed that was up next in the metronome ROM, a signal would be sent to invert that pixel and the address for the metronome ROM would be incremented.  The ROM that was being used depended on the state of the machine, which would simply run in a loop.  It switches states when a timer reaches a threshold that is dependant on the BPM set by the Menu.  One thing to note is that there was enough of a delay involved throughout the process that the VGA would move past the metronome ROM and throw them out of sync, causing only a small portion of the needle-space to be inverted.  We were able to circumvent this by running this state machine on the 50MHz clock, which is twice as fast as the VGA clock. 

![](https://i.postimg.cc/zv6KpRdh/IMG-20181214-121748.jpg)
                                                        Full menu
 
# Results
Several functions are available on this project: First, the users can hear a precoded "demo" track by switching demo track button to "on". The play will immediately generate. Second, users are able to play the synthesizer by using the keyboard, just like a synth piano. We recommend switching to the keyboard view by entering from "view keyboards". This will switch to the screen with a provided piano key. When the corresponded keys are pressed on the keyboard, the animation on the VGA will highlight the corresponding key which will give a better idea when playing the piano. It currently supports two key cord which allows them to be displayed at the same time visually and by sound.Users can switch back to the main menu whenever by pressing "Esc" buttons. Third, it has a metronome with changeable speed, once the metronome is on, the sound will be generated and "metronome" figure will go live, there are four-speed options available. With different speed, the metronome sound and figure will also change to the new corresponding speed. Note that the metronome can run simultaneously, so it is convinient to use when playing the keyboard on the device. Last, the output sound can be modified to different sound options: One is the string, another is brass, the latter has deeper sounds. 
To control the synthesizer,the user can use the "down" "up" button on the keyboard to switch between the vertical bar, the selected bar is highlighted to remind users. To select horizontal bar, users will use "enter" to switch from selecting column bar to horizontal bar by using key "left" and "right". 


# Conclusions
This report aims to introduce details of  DE2-115 synthesizer. Overall, it is a combination of using VGA and audio codec device. The VGA recognizes the menu picture by recognizing each pixel color status. The audio codec convert digital impulse to actual sound. The visual effect of the synthesizer are supported by design of several state machines. This synthesizer can play synth sound, it also allows the users to play it by them self just like a synth piano. It provides a animated keyboard for convenience. It also has a metronome, capable of switching speed, which is a good company when playing with piano on the device. Last, it can switch between different sound modes which has different sound effects.
Overall, we had a really rough start, but we were glad that our effort finally pay off and we managed to add our own design to the original prototype and makes everything works properly. During the project, we also managed to enhance our design ability and improved out understanding on Verilog code and digital circuit.











# Citations
To set up the clock and various signals to control the VGA output(hsync, h front porch, h back porch etc,) we referenced this page.
https://timetoexplore.net/blog/video-timings-vga-720p-1080p

The framework of our project was a heavily modified version of the DE2 Synthesizer from the DE2 System CD.  We used this to investigate and learn how to utilize the audio codec chip and the serial communications.  