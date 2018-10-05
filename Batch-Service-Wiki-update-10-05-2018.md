

BatchService <br>
** This method will return all the batches in the database

Function: findAll()
EndPoint:bathches/
Resources: 

** This method return corresponding with the given id parameter

Function: findBatchById(int id)
EndPoint:vbatches/{id}
Resources: 

** This method returns a list of batches from the database based on the 
   given batch name

Function: findBatchByName(String name)
EndPoint: batches/name/{name}
Resources: 

** This method returns a list of batches from the database that 
   corresponds with the given trainer id

Function: findBatchesByTrainerId(int trainerId) 
EndPoint: batches/trainer/{trainerId}
Resources: 

** This method takes in a Batch object and persists it into the 
   database

Function: addBatch(Batch batch)
EndPoint:batches/addBatch
Resources:

** This method takes in a Batch object and updates that object in the 
   database
	
Function: updateBatch(Batch updateBatch)
EndPoint: baches/updateBatch
Resources:

