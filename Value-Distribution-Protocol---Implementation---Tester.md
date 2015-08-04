the VDP is separated into 2 objects: 

(a) ‘ProtocolFunction' (protocol_function.py) which is responsible for the  calculations
implements execute(fIn):
which calculates fOut, given a current bid, and the history of past bids.
input parameters (see fIn object):
- ‘bids_info’ - an array of all the contribution's bids (bid : (tokens,reputation,stake,owner(userid)) )
- ‘current_bid_info’ - is the current bid being processed, (being the last bid in the array).
- ‘total_system_reputation’ - the total reputation of all users in the current Org.(to be used in the ‘evaluation' calculation)

output parameters (see fOut object):
- ‘evaluation’ -  current evaluation(value) of the contribution as a result of the current bid.
- ‘rep_distributions’ - the distribution of the current bidder’s reputation stake, between all previous bidders (including himself) its a dictionary (key = user id / value =  distribution value)

(b) ValueDistributer (value_distributer.py)  
implements: process_bid(current_bid):
- validates the current bid.
- uses the ProtocolFunction Output to distribute the current bidder’s reputation stake between the previous bidders. in the relevant userOrgenization model object.
- gets the new evaluation from ProtocolFunction Output, and updates the current bid’s 'contribution_value_after_bid'

Testers:

the protocol_function tester is the more relevant tester which actually tests function calculations,
the value distribution tester just simulates the db writing process (to make sure this flow works correctly).
in order to test protocol function implementation, it is sufficient to use the protocol function tester. 

inside  ‘tester' directory we have 2 testers one for each object:
===============================================================================================================
(a) ‘protocol_function_test.py’ :
prerequisites: none.
tests function calculations,
we can modify the ‘bids’ and ‘total_sys_rep'  where the current bid being the last bid in the bids array,
and run   ‘protocol_function_test.py’. (you can view the tester debug output also in the file: ‘protocol_function.log' ) 
===============================================================================================================

(b) ‘protocol_test.py’ :
prerequisites: install python ‘sqlalchemy’ module, by executing the following:  'pip install sqlalchemy’.
a stand alone client that simulates the bid process and  writes the results to an sqlite tester.db file.
first it loads the data upon which we simulate the bid process - then runs the bids one at a time, and writes the results to the DB(for every bid processing)
you can,
-see the debug output in the ‘protocols.log’ file, 
-browse the tester.db file to make sure the reputations, and tokens are distributed appropriately, as well as the bid’s ‘contribution_value_after_bid'.

instructions:
1) delete ‘/tester/tester.db'
2) overwrite the following files in the ’tester’ directory:
classes.py, model.py, protocol_function.py, value_distributer.py
3) modify  input data files: data.py, users.json, in order to manipulate users and bids info
4) run : ‘/tester/protocol_test.py’ ,see the debug output  in ‘protocols.log', and browse the ’tester.db’ sqlite file to see results

DISCLAIMER: the  ‘protocol_test.py’ has been written quick and dirty and should be improved, 
main motivation was to easily simulate bids from different users. (and check the db writing process)
 
data loading has a few assumptions:
1) in data.py :
‘contributors[i].contributer_id', and 'bids[i].owner’ are user ids, but notice that
user id is established according to the order appeared in users.json
2) there is only one contribution created in the load process. (its id is 1)
===============================================================================================================