BMX Status update
=================

This is a general update on the state of affairs since last two weeks.

Hamdi's visit and the front end
===============================


RFI measurement
---------------

Hamdi's visit turned out to be very profitable. We have set up an RFI
measurment set-up that we will try in the three candidates sites at
BNL (see below). The setup couples an omni-direction antenta and we
have two: a 0.5-7GHz one and another 0.2-2GHz log periodic one, that
has just arrived, costed $2k and has one dipole bent.  But it also
came with two autographs. The measurement setup talks to network
analyzer via ethernet cable with a simple Hamdi provided python script
that saves data to a text file, this should allow us to do analysis,
but note that time resolution is not quite enough to follow the
radar. With an optional add-on for the VNA, we can rectify this and
get real-time full 40MHz or 160MHz bandwidth. With fast enough
development of FGPA backend, we can go around that as well.

Front-end design
----------------

We had long discussion over pros and cons of various front-end
designs. The bottom line is that at least initially we want to keep
our options completely open and ordering enough pieces so that we can
try various set-ups easly. In general we will need to be capable of
dealing wiht 4-ports coming from 2 polarizations and either two dishes
or one set of dishes and set of cold loads.

CBASS uses 90 hybridization of both linear polarizations so that they
can effectively cancel gain variation difference they would have had
between P1 and P2 branches were they completely decoupled. For us it
is not clear if polarization matters that much and if we are willing
to pay SNR price to do it, but we want to keep the option open.

TASK: study further CBASS design and see if it can be simplified,
since we only measure the P1^2+P2^2 in a balanced way. Do we need a
90deg hybrid or can we get away with 180deg hybrids alone?

Gain variation measurement
--------------------------

It became clear that we want to measure and characterize gain
variations in the lab. This is important because it sets the
differencing scheme, but it is also important because the frequency
dependency of gain variations seems to be virtually unknown. We
therefore want a setup that will measure gain variations
**simulatenously** at two frequencies. At the end we want to express
this in some sort of power spectrum of gain variations, both in time
and frequency coordinate. This will allow us to very efficiently
simulate everything in software.

At simplest, a temperature controlled experiment looking like this:

fix T white noise load (can be ice water) -> LNA -> splitter -> 2
bandpasses -> 2 diodes ->2 DC measurements

should do. A more complicated set-up has been seen in a paper by
Weinreb using phase-locked setup, which should presumably be much more
accurate. Interestingly, as temperature drops, LNA's gain goes up, but
so do *relative* gain variations. Weinreb's setup did not measure two
frequencies at the same time, but it should be easy to generalise his
setup to this. If gain variations are very frequency independent, 1/f
suppression within instrument by frequency differencing  could be possible.

Temperature stability can be obtained by submerging everything in a
dielectric liquid, further submerging everything into a bucket of iced
water.

Hamdi will look at his own setup, but we could also do something here.

TASK: look into and implement gain variation measurements

Hardware lab sky
----------------

We came up with an idea for a neat contraption that will help us test
things in the lab. The idea is to be able to create cold load
temperature differences in a controlled fashion. System would be
composed of two pieces: a pair of cold loads immersed into fixed
temperature liquid (say liquid nitrogen) to simulate two polarizations
pointing at one point in the sky. Another set, this time more
complicated, consisting of thermodynamically coupled heating element,
temperature measuring element and two noise sources, i.e. 4 resistors
bundled together, that would allow it to heat a certain amount above
the ambient temperature. This could give us a pair of 77K and a pair
of 77K+deltaT sources that we could use to test various front-end
designs without going on sky immediately.

TASK: first think a bit harder and then maybe design hardware lab sky
if people think it is a good idea.

Continuous tone gain measurement
--------------------------------
There was some disagreement on whether continuous gain measurement
using a injected tone could work or would overwhelm FGPA. It must be
noted that a simple auto-correlation measurement at fixed delays (or
cross-correlation with a copy of injected source) could actually be a
very cheap FGPA-wise (you just multiply with a delayed copy and
accumulate). There are many points where this could go wrong also in
amplitude and frequency stability of the tone, etc, but it is not
clear one should immediately discount it as it would be the most
loss-less way of doing it.

TASK: implement a simple tone measuring gain while also taking data to
investigate this possibility.

Purchasing
----------

We have some pieces, need more. In particular:

TASK: buy what is missing, a few 90 deg couplers and a set of bandpass
filters


YbCo components
---------------

At some point we got all very excited about possibility of
implementing passive radio components in YbCo, which would make them
essentially lossless at LN temperatures. Paul took Hamdi to talk to
Qiang Li, where this enthusiasm was somewhat extinguished, because
Quiang can only make small areas (1cm^2) of these thin films, plus he
seems maybe somewhat pissed off at us. Anyway, still worth looking
into this since YbCo films can be purchased commercially at reasonable
prices.


SITE SELECTION
==============

It turns the white house is out of question, since the water treatment
plant use it for storage (uhm, seems they are storing gym equipment)
and more importantly they lock the fence out of working hours and are
unwilling to give us the keys, but we need access to the instrument
24hours. So, surprisingly efficient people at F&O have given us three
options, which Paul and I went to have a look at.

A)

http://www.bnl.gov/maps/point.php?Lat=40.87818&Lng=-72.85664

Close to white house, flat ground, can get electricity from water
treatment plant.

B)

http://www.bnl.gov/maps/point.php?Lat=40.86994&Lng=-72.86611

The overflow basin for meteoric water, but apparently it hasn't been
flooded for many years, as long as people remember. It is some 10-20m
deep and therefore it should offer significant RFI shielding. This
could potentially be even an issue, since the walls are quite steep.
There is a small hut there, which has electricity and maybe even network.


C)

http://www.bnl.gov/maps/point.php?Lat=40.85342&Lng=-72.89051

This is on the other side of the lab. Most likely it would be worse,
but might be better.

TASK: Get 1 day of RFI integration at all three sites and then decide.


DISH BUILDING
=============

A surface has been cut and installed on one pizza-slice, but it sags a
bit too much, which was confirmed using direct measurements. Since
then, Paul S and Justine are working on intermediate support, which
should be finished and proto-installed as I write this.


SOFTWARE
========

It turns out that it would be very interesting to have a full signal
simulator in order to see the time-scales and frequency-scales of
various components. This would allow us to get requirements on gain
stability for whatever difference scheme we will use.

Evan has picked up the basic code and he will revert it to transferring
sources from ra-dec to  alt-at frame rather than other way round. This
has a nice property that we can make source below horizon
invisible. :) Should also allow us to integrate.

TASK: Evan to finish his assignment, Anze to look into CRIME code to
produce fine frequency maps of the foregrounds and actual signal.

Beam simulator is correct for the 100m dish (module a phase factor
that needs fixing, but shouldn't change much), but the current
approach probably fails for simulating 4m in precision, since we are
not in the far field regime when we hit the reflecting surface. Jeff
suggested that HFSS might just about be used to simulate our entire
system from OMT onwards. This would be a first and quite unprecedented
and hasn't really been done before (we can afford this due to our low
ration of system size to wavelength, precisely the same reason why
standard approaches fail).
