Welcome to the Bournemouth Processing_Open_Day 2020 wiki!

## What
Explore creative coding using Processing; Drawing machines, thermal printers and LED Matrixes will be responding and visualising live coded audio.  

Take part in a range of activities and learn the steps to make your own visualisations!

The event has been put together in collaboration by academics at the Arts University Bournemouth and Bournemouth University with special (and helpful!) guests of Make Bournemouth.

The day will come to an end with live performances of both audio and hardware, creating original artwork for future exhibitions.

!!UPDATE!!

Well no surprise that due to the global pandemic, this all got postponed! Still thinking of alternatives - likely summertime though! It also might be a little different, such as venue change, music / sonic changes given availaiblity of participants - OR we run it online... 
Processing have been holding their community day online... 

## Why

We're taking part in this years Processing Foundation's Community Open Day - which proves to be a great opportunity to get ourselves organised to showcase existing and create new work. A assemblage of collaborators have come together to bring their practice into the field. We hope to bring the community of creative coders from a range of disciplines together from Bournemouth and the South West. By putting together these activities it is hoped that we are able to boarded our scope of active computational creative practitioners. 


## When
~~Sat 16th May 2020~~
not sure - maybe August or September? Early September could be a good time - a couple of months from now (early June) to get back into the flow, lockdown easing either partially or fully... 


## Where - UPDATE - 
Buffalo Bar, Landsdown, Bournemouth, BH8 8AD - Upstairs. 
We get there for 1pm, set up and get on it straight away! 
space for multiple activities throughout the day (see below) with access to power. 
We need to re visit the site and guage what equiptment we need to take (tables / chairs / pool table cover, window blackout).

Again this has all gone out the window now - no venue currently thought about / highlighted. 
Likely somewhere that permits 2m social distancing! 
OR
We run it online which I think could work quite well. apart from Latency issues but perhaps that's a Brian question as was looking into options. 

## What we need
Hardware
* LED Matrixes
  * 8x AdaFruit 16 x 32 boards
  * Several custom 8x8 grids (large)
  * LED cube? (Brian)
  * PSUs for LEDs and drawing machines
* Projector 
  * Short Throw / Rear Projection - large screen size
* Thermal Printers
  * Several, running via Processing on Pi 
* Drawing Machines
  * PolarGraph / CoreXY machines - maybe 3  
* Audio extravaganza 
  * Evening of music and reactionary visuals!

* Couple of extension cables each space
* laptops for each space (bring own?)
* Find out what audio ppl. need (I know the PA is something you can plug into easy (phono cables)). 
*  Audio in cables for laptops? Or [OSC](http://opensoundcontrol.org/implementations)
* built in laptop mics or external jobbies?!  (USB)
* Cover for pool table
* blackout for the windows (Buffalo to do?)
* projector screen? investigate low (blanket?) cost OR Ed's got 2x 40inch screen thingies 
* projectors - got a fancy new one
* another visit to site - check power - check space - create 'floorplan' to place everybody
* Transport (Ed to get van from work?)

* Audio people requirements!
* find out what they are!!





----

## Drawing machine (DM)
Live passthrough from Processing to GRBL functions
Processing sketch for above
* include GUI for paper size, artwork spacing / scale etc
* set zero / home
* range of variables and sliders
* other machine control?
* pen position on screen? 

## DM Sketches
A couple have been suggested, and a few have been started:
* Joy Division esque linear waveforms of captured audio, plotted point by point along a line. Perhaps one line (row) per minute, subdivided into 20 segments with total 10 rows.
* similar waveform but plotted in a spiral, real time / near real time
* create a function that listens to audio over a set time, and generates predefined forms to be plot on the page, not real time drawing. Was thinking of a Kandinsky drawing, with geometries appearing randomly on the page. 
*squares / grids / cubes generated through audio analysis  

## FadeCady (FC) 8x8 grid 
What's going on here then!
## drafted and sent off for 16 cubes to be cut
## quote of £25 each - to £350. £100 in credit, £250 to pay / 16 = £15 each
## Assuming they fit together perfectly, its only a matter of construction, possibly painting black, installing the reflective tape, joining the 4 together

## FC Sketches
What are we visualising here?! 
* WirlyNoise Sketch - random (noise) - couple colour map or scrub through the noise function
* MetaBall - the Shiffman example runs on the grid well
* OPenCV - render the grid as a low res screen, perhaps audio changing colour, number / size of partials etc? 
* geometric lines / flashes / fills etc. A bit square pusher.


## Workshops

- 4 zones / areas
- Covering each of the hardware
- Hardware to have an introductory script running to get people going
- Each zone to have its own tech specialist to run that space, spend time running over the 
- Each zone to have its own audio person to collaborate with teh tech specialist, code, machine / hardware and  participants. 
-approx. 5hrs for the day between setup and breakdown periods
	
- 13:00 Arrive on site (setup) - maybe 1hr+ to setup? open the doors but make it aware its the nitty gritty setup phase
- 13:30 PCD starts - each zone / station / area to have a peice of tech, creative coder, audio person and participants. Demo of the machine with some basic scripts to explore the possibilities. Demo of some audio and what their approach is - conversation about what can be achieved, scope for the day's outputs. 
- thinking that we're doing our own thing - if anyone pops in, happy to chat / explain / work with...opposed to 'here Is how to use processing 101' 
- 17:30 begin a demo of each station / presentation of audio visual responses. 
- 18:30 Tidy up real fast 
- 19:00 Have to be out
- 19:30 drink booze!

-- other thoughts:
invite ppl. to bring own equiptment with them. We're not providing 10 Laptops for example. 
introduce processing as an IDE for creative coders.....

deliver some core things that gets everyone on board with processing - to help each other out and 
here we introduce the core approached to the day - audio reactive, libraries, some sketches that our guys have created
audio people to do a 10 min intro also where they can explain their work + demo their work + discuss opportunities for collaboration. 

## Examples / Inspiration
https://www.instagram.com/explore/tags/drawingmachine/

## Ideas
Have at least one drawing machine and one LED thing working out of the box so we can set those up on the day so it looks like we know what we are doing.
Live drawing machines - MQTT sending a small drawing from anyone.
Warping images or geometric shapes.
Physical interface [nanoKontrol2 - Korg](https://www.korg.com/uk/products/computergear/nanokontrol2/) to affecting drawing machines and/or leds.

## Notes
We need to know processing and at a couple of libraries each

