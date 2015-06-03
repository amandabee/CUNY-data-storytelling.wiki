From Mike Stucka, one more CSVkit tutorial. 

Medicaid just dumped another big hunk of data, which is big enough to break
Access and probably large enough to slow down folks that only want to work
with their state's data.

An easy fix is csvkit, which is a beautiful little hunk o' software that
makes it easy to slice your data.

First time: [install CSVkit](./Tutorial:-Installing-CSVKit) 

From the command-line: `mv Medicaid-Hugely-Long-Filename-Really-Oh-My-God-Make-It-Stop13.txt
medpuf13.txt` (Did we lose you already? you might need some [Command Line Basics](http://amandabee.github.io/CUNY-data-skills/hands-on/csvkit.html) and I might need to consolidate my two [command line rundowns](http://amandabee.github.io/CUNY-data-skills/hands-on/command.html))

We're going to use csvcut to figure out what this file is. Gotta tell it
we're working with tab delimited, not a true CSV, so we need the `-t` flag.
And let's just have csvkit tell us what our columns are with the `-n` flag.

    csvcut -t -n medpuf13.txt

column 12 is the provider state. I can take a quick look to see how that
state is actually listed:

    csvcut -t -c 12 medpuf13.txt    (then, Control-C)

It's an abbreviation, such as FR for the American state of Freedonia.

So let's just grab all of the one state's stuff, telling it to look in our
column of interest for our matching pattern of interest in our file of
interest, then dump the stuff to a new file.

It's one command:
`csvgrep -t -c 12 -m "FR" medpuf13.txt > medpuf13freedonia.txt` 

It's going to take a number of minutes to process the original file, which
is around 2gb, before bringing you back to the command line. A dump of a
state might run about 8mb per 1 million residents. Be wary of providers
with offices in adjoining states.

