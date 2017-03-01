<h1>Establish a connection</h1>

<p style='background':'darkblue'>
var mysql      = require('mysql');
var connection = mysql.createConnection({
  host     : 'example.org',
  user     : 'bob',
  password : 'secret'
});</p>