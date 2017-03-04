<h1>"Create" function</h1>
<h3>Use "INSERT" to create a new record in an existing table</h3>
<ul>
  <li><ol>Method 1: Input SQL commands directly<li>INSERT INTO 'table_name' ('column1','column2', ..., 'columnN') VALUES ('data1', 'data2', ..., 'dataN')</li></ol></li>
  <li><ol>Method 2: Use the Workbench interface
    <li>Run a query on the table to populate the "Results Grid" pane.  For instance, "SELECT * FROM 'table_name'"</li>
<li>The results will appear in a pane below the query pane (about the middle of the page), click into that grid in an empty row at the bottom</li>
<li>Input the data you wish to add, then click "Apply" in the lower right of the "Results Grid" pane.</li>
<li>Workbench will show you the SQL commands it intends to run - click apply</li>
<li>The table should now be updated with the information you've input.  Re-run the query to check that you've inserted the data as you intended, and you're done!</li></ol>
</ul>

<h1>"Read" function</h1>
<h3>Use "SELECT" to query an existing table</h3>
<ul>
  <li>Method: Input SQL commands directly</li>
  <li>Syntax: SELECT column1, ..., columnN FROM table_name WHERE columnA = valueA, ..., columnZ = valueZ</li>
  <li>The 'WHERE' clause is option and simply specifies the conditions for your query.</li>
  <li>You may include an 'ORDER BY' clause to specify 'ASC' (ascending order) or 'DESC' (descending order)</li>
</ul>

<h1>"Update" function</h1>
<h3>Use "UPDATE" and "SET" to change an existing record</h3>
<ul>
  <li><ol>Method 1: Input SQL commands directly<li>UPDATE 'table_name' SET 'column1' = 'data1', ..., 'columnN' = 'dataN' WHERE 'colA' = 'valA',...,'colZ' = 'valZ'</li></ol></li>
  <li><ol>Method 2: Use the Workbench interface
    <li>Run a query on the table to populate the "Results Grid" pane.  For instance, "SELECT * FROM 'table_name'"</li>
<li>The results will appear in a pane below the query pane (about the middle of the page), click into that grid on the entry you wish to edit</li>
<li>Input the data you wish to change, then click "Apply" in the lower right of the "Results Grid" pane.</li>
<li>Workbench will show you the SQL commands it intends to run - click apply</li>
<li>The table should now be updated with the information you've input.  Re-run the query to check that you've inserted the data as you intended, and you're done!</li></ol>
</ul>

<h1>"Delete" function</h1>
<h3>Use "DELETE" to remove an existing record</h3>
<ul>
  <li><ol>Method 1: Input SQL commands directly<li>DELETE FROM table_name WHERE 'column 1' = 'data1',..., 'columnN' = 'dataN'</li></ol></li>
  <li>*** If the 'WHERE' conditions are not added, then the query will delete all records from the table***</li>
  <li><ol>Method 2: Use the Workbench interface
    <li>Run a query on the table to populate the "Results Grid" pane.  For instance, "SELECT * FROM 'table_name'"</li>
<li>The results will appear in a pane below the query pane (about the middle of the page), into the row you want to delete and then right-click</li>
<li>Select 'Delete row(s)', then click "Apply" in the lower right of the "Results Grid" pane.</li>
<li>Workbench will show you the SQL commands it intends to run - click apply</li>
<li>The table should now be updated with the record(s) removed.  Re-run the query to double-check and you're done!</li></ol>
</ul>