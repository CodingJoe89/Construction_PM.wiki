Use the .query() method on an object, which is usually the connection object (created in section 1 of this wiki).

<p>There are three ways to use the .query() method.  In this project, the syntax shown below is most appropriate (.query(options, callback)), since the majority of the queries will be using a combination of joins and placeholders:</p>

<p>connection.query({</p>
<p>  sql: 'SELECT * FROM `tableName` WHERE `columnName` = ?',  //[an example query using placeholders]</p>
<p>  timeout: 40000, //[a 40 second timeout value] </p>
<p>  values: ['value'] //[The values to be filled into the placeholder(s) in the query]</p>
<p>}, function (error, results, fields) {</p>
<p>  // error will be an Error if one occurred during the query </p>
<p>  // results will contain the results of the query </p>
<p>  // fields will contain information about the returned results fields (if any) </p>
<p>});</p>

***IMPORTANT - See the section on ESCAPING VALUES***

<p>The other two syntaxes:</p>
<p>1) .query(sqlString, callback) - useful for a literal SQL query without any placeholders</p>
<p>2) .query(sqlString, values, callback) - if the query uses only placeholders (including joins or escape values in addition to placeholders indicates that the .query(options,callback) method should be used).</p>
