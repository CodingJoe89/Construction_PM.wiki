1. Call the .end() method:
<p>connection.end(function(error) {</p>
<p>  // The connection is terminated now</p> 
<p>});</p>

This stops all queries in the queue and if a fatal error occurs before exiting, the method returns an error.  Regardless of any error, the connection still terminates.

<p>2. Call the .destroy() method:</p>
<p>connection.destroy();</p>

This immediately terminates the connection and guarantees no more events or callbacks occur.