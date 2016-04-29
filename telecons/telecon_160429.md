Telecon 060429
==============

Dish status
-----------

Cross-bars measured and attached and seems to fit, but at the moment
still clamped rather than screwed. On Monday Justine and Paul S will
finish the intermediate support pieces and upon putting everything
together we should get a feel for how solid everything is.

Phenix will need to get back into high bay towards the end of May: we
can probably continue building in the corner, but need somewhere to
store built pieces. Paul S to talk to Ron Gill to investigate
possibilities.

Sites
-----

White house (dilapidated shed) is out of question, but three other
sites have been suggested.

  * Shallow dry pond
  * Overflow basin
  * Woods near pump well

Overflow basin the most promising, but need to do individual RFI
measurements first before we proceed. See the relevant github issue.

RFI measurements
----------------

POC has some trouble making Hamdi's code work, but they will
coordinate to get libraries in order.

We'll probably do the first measurement based on signal hound, since
it doesn't need generator to work (laptop + some battery pack will
probably do and would also allow us to have amplification).

There are signal hound python wrappers, but they are windows only,
since they rely on a proprietary windows dll. This leaves Anze and
Erin in the cold about how to run them. But maybe the spike software
has some logging capability?


Glen from Columbia
------------------

POC, Sergio and Jim to visit Columbia on 25 May to discuss what we do
here and their RFI expertise. They seem to have a person that knows
much about spectrometer algorithms that we'll need to implement in the
FGPA.


Software
--------

Evan and Anze are making incremental fixes to the software. Time to
move from python notebook to objectified code. bmxsim will be moved
from gitlab to github, since it is less annoying.

