<h1>Establish a connection</h1>
<h3>1. Require MySQL</h3>
<p>var mysql = require('mysql');</p>
<h3>2. Create a connection</h3>
<p>var connection = mysql.createConnection({</p>
<p>  host     : 'localhost',</p>
port : '8000',
<p>  user     : 'root',</p>
<p>  password : ''</p>
<p>});</p>
<h3>3. Apply the connection</h3>
<p>connection.connect(function(error){</p>
<p> if (error) {</p>
<p>   console.error('error connecting' + error.stack);</p>
<p>   return;</p>
<p>}</p>
<p> console.log('connected as id' + connection.threadId);</p>
<p>});</p>

See https://www.npmjs.com/package/mysql#establishing-connections for more details and options.

