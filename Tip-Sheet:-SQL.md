I'll be (slowly) adding queries here, as I need them.

## Filling one column with values from another

SQL is a very precise language. To fill a column, you're really just updating it from its current value (nothing) to a new value that you've described. So if you have a table called "distances" and a column it it called "miles" you can add a new column, "square_miles" and fill it thus:

    UPDATE distances SET square_miles = miles*miles
    
SQL isn't actually case sensitive, but I want you to stick with the convention of putting commands in ALL CAPS so that when I look over your queries I know what you think is a command and what you think is a name or value from your table. `UPDATE`, `SET`, `WHERE` are all SQL commands. `distances` and `miles` and `square_miles` are terms you introduced when you named your table and columns. 

The `*` asterisk is a funny little character. In an SQL query it means "anything and everything." So `SELECT * FROM {table_name}` will just select everything in that table. But it is also avialble to us as a mathmatical operator: `miles * miles` multiplies `miles` by `miles`. 


## Splitting one value into two (or three)
If you've got your data in a MySQL table or a Postgres table or a CartoDB table (which is really a PostGIS table), you can still do a lot of manipulation on it. 

Let's say you've got a column of "borocd" values -- plenty of NYC data comes with just that. The first digit (the hundreds) is the boro code, the next two (tens and ones) are the CD. And you need to separate them. You can do that in [Excel or Calc](Tip-Sheet:-Spreadsheets) with a `=RIGHT()` function. PostgreSQL is not much different -- it, too, includes [string queries](http://www.postgresql.org/docs/9.3/static/functions-string.html) that will take `n` characters from the right or left of a string:

    SELECT big_string, RIGHT(big_string,2), LEFT(big_string, 1) FROM {table_name}

You can run that query in CartoDB to see it in action. It does exactly what `=RIGHT()` and `=LEFT()` do: it takes two variables -- the string to trim from and the number of characters to grab. If you're happy with the results, you can use an `UPDATE` query to populate new columns. For now use CartoDB's GUI to add two columns, `boro` and `cd`. 

    UPDATE {table_name} SET boro = LEFT(borocd,1), cd =  RIGHT(borocd,2)
    SELECT big_string, RIGHT(big_string,2), LEFT(big_string, 1) FROM {table_name}