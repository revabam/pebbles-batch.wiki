

BatchService <br>
** This method will return all the batches in the database <br>

Function: findAll()<br>
EndPoint:bathches/<br>
Resources: <br>

** This method return corresponding with the given id parameter<br>

Function: findBatchById(int id)<br>
EndPoint:vbatches/{id}<br>
Resources: <br>

** This method returns a list of batches from the database based on the 
   given batch name<br>

Function: findBatchByName(String name)<br>
EndPoint: batches/name/{name}<br>
Resources: <br>

** This method returns a list of batches from the database that 
   corresponds with the given trainer id <br>

Function: findBatchesByTrainerId(int trainerId) <br>
EndPoint: batches/trainer/{trainerId}<br>
Resources: <br>

** This method takes in a Batch object and persists it into the 
   database<br>

Function: addBatch(Batch batch)<br>
EndPoint:batches/addBatch<br>
Resources:<br>

** This method takes in a Batch object and updates that object in the 
   database<br>
	
Function: updateBatch(Batch updateBatch)<br>
EndPoint: baches/updateBatch<br>
Resources:<br>

