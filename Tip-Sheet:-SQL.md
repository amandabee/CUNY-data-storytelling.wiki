I'll be (slowly) adding queries here, as I need them.

## Splitting one value into two (or three)
If you've got your data in a MySQL table or a Postgres table or a CartoDB table (which is really a PostGIS table), you can still do a lot of manipulation on it. 

Let's say you've got a column of "borocd" values -- plenty of NYC data comes with just that. The first digit (the hundreds) is the boro code, the next two (tens and ones) are the CD. And you need to separate them. You can do that in [Excel or Calc](Tip-Sheet:-Spreadsheets) with a `=RIGHT()` function. PostgreSQL is not much different -- it, too, includes [string queries](http://www.postgresql.org/docs/9.3/static/functions-string.html) that will take `n` characters from the right or left of a string:

    SELECT big_string, RIGHT(big_string,2), LEFT(big_string, 1) FROM {table_name}

You can run that query in CartoDB to see it in action. It does exactly what `=RIGHT()` and `=LEFT()` do: it takes two variables -- the string to trim from and the number of strings to trim. 