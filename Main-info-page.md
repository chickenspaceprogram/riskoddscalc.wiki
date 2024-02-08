Welcome to the riskoddscalc wiki!

This is a quick overview of what everything here does. If you'd just like to use the final product, visit it [here.](https://chickenspaceprogram.github.io/riskoddscalc/)

It's pretty simple to use, just enter the number of attackers and the number of defenders. Do note that you need to use the number of attackers who can actually attack, not the total number in the attacking space. Don't count the one that you leave behind, only count the number who can actually fight in the battle.

As for the code behind this, it's pretty terrible, but it works. There's a massive JSON file containing the probabilities of the attacker winning any battle from a 1v1 to a 1000v1000. I created this JSON file by modifying a (kinda terrible) python script I made a year ago to output a massive lookup table. The script is included here; if you want a bigger table go ahead and make it, the script is pretty fast. I didn't bother properly coding something in JS since I'm lazy and this worked.

Pardon the no-frills approach here, I just wanted some sort of online odds calculator that gave exact results. Everything else that I could find used some form of Monte Carlo simulation, which wouldn't do. This little app should give you the exact probabilities.

Maybe at some point in the future I'll get around to making something (likely using Markov chains, maybe I'll figure out a better way) that could do things like show the expected number of troops lost for both sides or something like that. I haven't planned that out yet, but if I ever throw something together in python I'll put it up here as well.