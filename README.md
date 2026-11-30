# Python-Based-Asymptotic-Simulation-of-Vocal-Pitch-Inaccuracies-
This project is inspired from hearing people sing out of tune. I have identified two ways one can be out of tune:
1. note is too close to their frequency limit
2. random inaccuracy

We attempt to tackle both problems in this program, outputting an array and sound of what 'badsinging' sounds like subject to a few parameters. Below I introduce some commands I have defined in this project. 

notetofreq(notes)

This transforms an array of notes put in the format [[note 1,octave 1],[note 2,octave 2],...,[note n,octave n]] to [frequency 1, frequency 2,...,frequency n]. This allows for computation of frequencies of notes from an easy input format, instead of having to calculate frequencies by hand for all notes. notes are put in scientific pitch notation, so a4 will be [a,4] on the first row. 

badsinging(notes,fmax,k,a)

We define a few terms:

faim is the frequency aimed by the singer, so for a perfect singer, faim=fout

fout is the output frequency by the singer, which varies depending on skill level

fmax is the maximum frequency possible to achieve by the singer 

k is the 'skill constant', which is reasonable at k>2.5 if 0<fmax<5000

a is sensible at 0-10

This command outputs a list of frequency accounting for both inaccuracies in singing. To simulate a note correction from note being uncomfortable to sing close to the frequency limit fmax, we need a function that is roughly the identity function faim=fout at faim<<fmax, but bounded by faim=fout above, and a horizontal asymptote at fmax=fout. We use the function:

f=fmax-fmax/k*log(1+exp((fmax-faim)*k/fmax))

The does not account for frequencies below, which is a limitation of this programme, which mainly aims to tackle high frequency induced inaccuracies. 

The faim for each attempt is also dependent on the previous note output. If the singer has already sung a note out of tune, they will aim for the next note based off the wrong previous note. When the next note is lower than the previous, we use the actual interval. This is what causes choirs to go flat on longer acapella passages.  

After feeding faim through the function, we the randomise the frequency output by a Gaussian distribution with standard deviation a to account for random inaccuracies in pitch. 

play_pitch(freqs,duration)
This plays the frequencies. 

I have included a sample note and duration array based off the hymn, Once in Royal David's City. 

