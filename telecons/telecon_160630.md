BMX Status Monthly telecon
==========================

Present: Paul OC, Paul S, Arena, Slosar, Haggerty, Rescia, Haupt,
McMahon, Gerras, another McMahon student

100ms data
----------

Both POC and Slosar have looked at this data. Data is taken with 50Ohm
terminator at input. It shows clear spikes at Nyquist and 1/2 Nyquist
frequencies associated with the 4 ADC round-robin as it can be
seen. In additions there is a very clear 1/f with knee at around
10MHz. But these observations are really very atypical, since the
noise of the amplifier will likely swamp all these effects making them
irrelevant.

Paul's quick noise analyses indicated that this 12-bit ADC actually
has something like effectively 10.5 bits noise value which is very
good.

100ms contains 2.5e8 words or 4e9 bits. Transferring this over 5Gbs
USB 3.0 should take 0.8s, but Haggerty allegedly reports 2x43 seconds
corresponding to something lioke 50Mbs, which is 10x slower than even
UBS 2.0 (which should deliver 500Mbs).


TODO:

*) JH to investigate why is download so very slow
*) JH to investigate if we can talk to the board outside GUI walled
garden
*) JH to investigate if we can convince board to give us 4 most
significant bits and control individual gain (which would decrease
dead time and the expense of less dynamic range)

*) JH+SR to take further data:
- attach to signal generator and take pure tones at various amplitudes
- terminate an amplifier with 50Ohm and feed pure noise
- attach the log-period antenna and pick up crap in our vicinity

Dish and Site
-------------

Work on dish is progressing slowly but steadily. Ron Gill stick its
head into the lab every now and then and nods
semi-approvingly.

Justine and PS will try to re-engineer a couple of pieces before going
into full steam production. PS has learned how to use AutoCAD and
will have machinist-level drawings available soon. There is a question
of how to machine these parts and deal with potential workshop
grievances. Should we go straight to external manufacturers or
what. Don't want to make too much noise and neither risk getting into
trouble.

Site: electricity is available from 839 (pump station), the closest
building with real network is some 600 feet away, just a bit too much
to run full speed network. One can get a cheap repeater. There are
several arrangements and we need to think where to put pieces. At one
one end, you put both LNA and FPGA at the OMT and then drag the 10Gbs
cable to the 839 hut and have all electronics inside there (or next to
it). Or you can amplify the signal at the OMT and have FPGAs and
computers sits in a drybox next to the telescope. We'll think these
things through as we go along. There are cheap low-noise radio-optical
and back transducers that POC heard of at the conference.

PS came with preliminary designs for tower. None of this looks very
difficult with american style wood joinery all over the place. Need to
be careful with modularity -- ideally everything should be liftable by
two people so we avoid working at heights, lifts, etc.

Trick is to have nothing "permanent". Permanence brigs with it all
kinds of bureocratic issues.

Evan presented his first attempt at the photogrammetry. Used a
commercial software "Photoscan" that is not that terribly expensive (a
couple of hundred bucks for a non-pro version). Things don't look
terrible, you can see the dish. But the model is not perfect and it
seems the software has trouble coping with shiny surfaces. JM
suggested use of photogrammetry stickers with flash + underexposed
pictures so that all you see is the stickers. Apparently this approach
worked very well for CMB experiments. More work to happen and Evan to
work with the summer high student to see if more progress can be
made. Finally, JH suggested AprilTags, but to me these seems to be
more focused on robotics rather than precision measurement.

Things doable by end of July.

TODO:

*) AS and PS to investigate what is the optimal way of getting parts
 machined without shit hitting the fan
*) AS and PS to investigate how to deal with the right amount of
 safety supervision
*) PS + ES to do a test screw of post-box "temporary" hold
*) POC to investigate about RFI-optical transducers
*) Evan + Sabry to work out photogrammetry


Feedhorn
--------

Remington more or less nailed it, with 3:1 bandwidth at >90%
coupling. On PS questioning, JM clarified that these OMTs act as very
efficient high-pass filters (nothing goes through below the start),
but very unpredictable low-pass filters (above target frequency you
excite many more modes and shit happens).
Conclusion was that the Remmington should spend a few days (but not
weeks) to optimize further for a smaller bandwidth, perhaps
900MHz-1.4GHz for a 1.5:1 bandwidth with even better coupling. We will
then need a low-pass filter but not a high-pass filter in our
front-end.

OMT can be lightly redesigned to allow for coupling of a tone without
massive noise price. Remington to investigate.

Another student presented some preliminary work on feedhorns. The
designed has now evolved and it is circular following some
CMB-detector inspired trickery. It is going to be great! Student or
plots will be shipped to BNL for final installation here.

Again, provision target is end of July.

TODO:

*) RG + JM to further optimize the design over next few days
*) RG + JM to incorporate tone injection coupling into OMT
*) RG + JM to build a prototype and confirm calculations by using
network analyzer and two of those OMTs coupling to each other.
*) JM + student to work out horn production and coupling to the OMT


Frontend electronics
--------------------

We have essentially all the pieces, except the the 90 deg hybrid and
low-pass filter, although POC has spotted the other.

SR talked about AD9914 digital signal generator. It can all a lot of
what we want. THe demo board costs $600 and you talk to it via USB.

*) POC to make sure we have low pass filter as it is really essential
 and also look for 90 deg hybrid.

*) SR to order DDS demo + board and learn how to drive it. Then test
 whether we can actually drive it by taking it JH where they can
 attach it to the ADC.

Backend processing
------------------

Slosar presented his polyphase filterbank implementations. It should
basically work, barely in CPU, surely in GPU. Slosar will soon get
account on the BNL GPU cluster where he will exercise his codes
properly and implement direct tone measurement.

PS raised potential issues with polyphase filterbank trickery and SNR
if two much "folding" is used.

TODO:

*) AS to test backed on GPU cluster
*) AS to spec out proper front end machine and talk to JH about how to
be able to connect these pieces together
*) AS to do some monter carlos to investigate possible loss of SNR
with this technique


Princeton Dish
--------------

We had a quick discussion of collaboration with Princeton on their
dish. It comes with Jarosik, Princeton students and is debugged. But
it could be a distraction if we spread ourselves to thinly. The idea
would be to build identical system and test it in cross-correlation
and long-integeration on site and go for single-dish more focused
observations at the princeton site.

TODO:
*) AS/POC to organise a BNL crew expedition to Princeton in
August and talk to Marlow and Jarosik.



