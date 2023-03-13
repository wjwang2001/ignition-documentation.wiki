Welcome to the ignition-documentation wiki!

# Data Processing
The pseudocode for processing session data in main.py is shown below. 

<img src="https://github.com/wjwang2001/ignition-documentation/blob/main/Images/pseudocode.jpg" width="400">

Unfortunately, we don't have a backend database to store the hands as of now, so we have to repeatedly process each line of the session data while converting them into [HandData](https://github.com/wjwang2001/ignition-documentation/wiki/HandData) objects.
Therefore, if you want to add some new type of data processing schema, you should create a class (e.g. SomeNewDataStruct) containing:
- a constructor (for initialization obviously)
- a function that processes [HandData](https://github.com/wjwang2001/ignition-documentation/wiki/HandData) objects (e.g. data_object_instance.processCompletedHand)
- a function that processes the data after reading all HandData objects (e.g. data_object_instance.processAllData)

The [GameTree](https://github.com/wjwang2001/ignition-documentation/wiki/Postflop-GameTree) object might be helpful in creating some of these schema.


# Poker Strategy

We can combine our population session data with GTO solves to develop a GTO/exploitative hybrid [preflop](https://github.com/wjwang2001/ignition-documentation/wiki/Poker-Strategy:-Preflop) and [postflop](https://github.com/wjwang2001/ignition-documentation/wiki/Poker-Strategy:-Postflop) strategy. 
