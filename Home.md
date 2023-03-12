Welcome to the ignition-documentation wiki!

The main.py file reads all the sessions in the sessions folder with the given filter (stakes + zone), and then converts them into HandData objects.
We then have preflop and postflop files that process these HandData objects, one at a time.

We combine population data with GTO solvers to develop our strategy. 
