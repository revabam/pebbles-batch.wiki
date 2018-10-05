Welcome to the pebbles-batch wiki! <br>
This wiki hold information about Service and the endpoint <br>

**** FYI "@Before and @After are both AOP annotations"  ***** <br>

** This executes after the methods in the service class<br>
function: @After <br>
          ("execution( * com.revature.services.*.*(..))")<br>

** This executed before the methods in the batch controller<br>
function: @Before<br>
          ("execution( * com.revature.controllers.BatchController.*(..))")<br>