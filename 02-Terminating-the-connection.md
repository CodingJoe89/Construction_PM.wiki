1. Call the .end() method:
connection.end(function(error) {
  // The connection is terminated now 
});

This stops all queries in the queue and if a fatal error occurs before exiting, the method returns an error.  Regardless of any error, the connection still terminates.

2. Call the .destroy() method:
connection.destroy();

This immediately terminates the connection and guarantees no more events or callbacks occur.