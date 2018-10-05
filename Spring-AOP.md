  <h2> This is a Class where a Spring AOP advice executes before or after the methods <br>
   in the services and controller is called/executed.</h2> <br>
   @author Obosa Nosa-Igiebor | 1806-spark |Steven Kelsey<br>
<ul>
<li style="list-style-type:none";>**** FYI "@Before and @After are both AOP annotations"  ***** </li><br>

<li>** This executes after the methods in the service class<br>
<b>function:</b> @After <br>
          ("execution( * com.revature.services.*.*(..))")<li><br>

<li>** This executed before the methods in the batch controller<br>
<b>function:</b> @Before<br>
          ("execution( * com.revature.controllers.BatchController.*(..))")</li><br>
</ul>

