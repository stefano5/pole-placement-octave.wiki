# GUIDELINES

## First example
After following the installation guide seen in the README file you can use this script.
You need to load the symbolic package, write your desired polynomial, then declare your matrix.
Suppose you want to assign all the poles to -1 (by the teory lambda=-1 => A.S.) then declare your desired characteristic polynomial: (s+1)^3.

Now, if you want just compute K:

![first example](https://i.ibb.co/QFgjmd2/solo-pp.png)

_PS: i use octave-cli without GUI inside vim. I'm a bad person, but this script should work anyway._

## Second example
Suppose you have the same system above. Now you want to see all the calculations. Just pass "edu" like fourth argument:

![second example](https://i.ibb.co/BnT3qqB/pp-edu.png)

The "check_pole_placement" variable show you the new poles of your system. 
NB: octave can make mistakes on approximations. Of course, the number -0.99998 is certainly -1.

## Third example
There is another argument: "check". This argument check the new controller showing you the eigenvalue of the controlled system. So you are sure that the algorithm did not make mistakes.
NB: if you use, like in the e.g. below, both the arguments you have the same check (which will have the same effect).

![third example](https://i.ibb.co/wh4wMtD/pp-edu-check.png)



# Other functions
There are other two functions that tell you if a system is reachable or not and if a system is observable or not.
Suppose to have the same system declared above:

![other function](https://i.ibb.co/Vqs0Ckr/obs-reach.png)

Here you don't have the intermediate steps because are they are trivial.