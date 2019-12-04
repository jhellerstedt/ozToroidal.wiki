Duplicate graphs: Ctrl + D
Duplicate wave (+rename): duplicate wavename waveNew


Display/activate Igor "terminal": Ctrl+J
Display/hide graph cursors: Ctrl+I


Autoscale graphe: Ctrl+A


**Displaying data**


1D waves: display wavename

2D waves: display; appendimage wavename

Appending data to graph:

Activate graph of interest, use commend append (or "AppendToGraph) wavename

- depending on what you are appending, you might have to use different flags, such as /vert (goes after append)


Summing 2 waves: 

     1.  duplicate a wave: duplicate wavename1 sumTest

     2.  sumTest += wavename2


Subtracting 2 waves (gives you a "difference" wave):

1.      1. duplicate a wave: duplicate wavename1 DiffTest
1.      2. DiffTest -= wavename2
1.      3. Difference data usually looks good in red-white-blue ("French flag") colourscale
    
- waves should be taken in identical situation (phi, theta, Ekin etc)