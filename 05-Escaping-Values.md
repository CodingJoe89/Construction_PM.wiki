<p>To prevent an "SQL injection" attack, it's important to escape all query values that come from a user.</p>

<p>An injection attack is when a hacker attempts to exploit a placeholder value by adding extra SQL commands.  For instance, instead of passing along just an ID value to a query, a hacker might try to input "ID_value; DROP TABLE table_name."  Unless the query is escaped, the server will complete each part of that input and the table_name would be deleted.</p>

<p>There are two methods to escape a value in a query:</p>

<h3>1) Use the .escape() method</h3>
<p> var userInput = 'some user defined value';</p>
<p> var sql = 'SELECT * FROM table_name WHERE column =' + connection.escape(userInput);</p>
<p> connection.query(sql, function(error, results, fields){</p>
<p>...</p>
<p>});</p>
<h3>2) Use '?' as placeholders</h3>
<p> var userInput = 'some user defined value';</p>
<p> connection.query('SELECT * FROM table_name WHERE column = ?', [userInput], function (error, results, fields){</p>
<p>...</p>
<p>});</p>
<p> NOTE: you may use multiple '?' placeholders, and the query will fill them with the values you provide in the order provided.  Although this looks the same as prepared statements, it is just using the .escape() method internally.  Also, when using this method, the query will replace ALL '?' instances, including those in comments and strings.</p>