Welcome to the ignition-documentation wiki!

# Data Processing
The pseudocode for processing session data in main.py is shown below. 

Unfortunately, we don't have a backend database to store the hands as of now, so we have to repeatedly process each line of the session data while converting them into HandData objects.
Therefore, if you want to add some new type of data processing schema, you should create a class (e.g. SomeNewDataStruct) containing:
- a constructor (for initialization obviously)
- a function that processes HandData objects (e.g. data_object_instance.processCompletedHand)
- a function that processes the data after going through all HandData (e.g. data_object_instance.processAllData)

The GameTree object might be helpful in creating some of these schema.

# Poker Strategy

We combine population data with GTO solvers to develop our strategy. 
