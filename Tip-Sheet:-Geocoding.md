If you're mapping points, you need latitude and longitude coordinates. Geocoding is the process of matching individual addresses to latitude/longitude points that can be mapped. If you're mapping shapes (states, counties, countries), take a look at my [Shapefiles tip sheet](https://github.com/amandabee/CUNY-data-storytelling/wiki/Where-to-Find-Shapefiles).

If you're using CartoDB to map points (rather than shapes), you're guaranteed to hit the cap on their free geocoding service. Honestly, if you have the money, their [rates are competitive](https://cartodb.com/terms#geocodings) and you should go ahead and pay for their excellent services. If, however, you don't have the money, or you didn't realize you should be rationing your requests until it was too late, all is not lost.

This is a rough round up of options. I welcome edits that maintain the general tone and priorities here!

+ https://geocode.localfocus.nl/ is new and promising. 
+ Peter Aldhous has a great [refine geocoder](https://github.com/paldhous/refine-geocoder)
+ [GPS Visualizer](http://www.gpsvisualizer.com/geocoder/)
+ Fusion Tables will do it, but their terms of service say you have to use that data on a Google Map.
+ Geocoder.us Will do one address at a time, or you can pay for a batch
+ CartoDB gives you a bunch free and you can pay for more.
+ More [suggestions](https://stackoverflow.com/questions/373383/geocoding-libraries)

## Promising rumors
R's ggmap package [does geocoding](https://stackoverflow.com/questions/18456075/how-can-i-batch-geocode-street-addresses-from-a-csv-file-in-to-r). [Scroll Down](#r) for a snapshot of how I've used it.

The [Data Science Toolkit](http://www.datasciencetoolkit.org/developerdocs#street2coordinates) includes a geocoder. [Mapbox has a tutorial](https://www.mapbox.com/blog/mapping-google-doc-spreadsheet/) that comes highly recommended. 

Texas A&M offers a [free service](http://geoservices.tamu.edu/Services/Geocode/). 

Luke Peterson wrote an [excel module](https://github.com/lukewp/dstk_excel) that he uses.  

In NYC [GOAT](http://a030-goat.nyc.gov/goat/userguide.aspx#f1b), which is maintained by the Department of City Planning, is worth taking a look at.  

The [Census](http://geocoding.geo.census.gov/geocoder/?form) will take batches of 1000 at a time. Look for the "Address Batch" link in the left-hand nav bar. Have more than 1000? Consider [`split`](http://ss64.com/bash/split.html)! Formatting matters. The Census provides a very handy, if cryptic, sample file at <http://geocoding.geo.census.gov/geocoder/Addresses.csv>:

> 1,4600 Silver Hill Rd,Suitland,MD,20746

What they mean is that you should submit a CSV in the form `id, street address, city, state, zip`. If your addresses are broken out differently, take a look at some of my favorite [spreadsheet functions](./Tip-Sheet:-Spreadsheets) for ideas about good tools for dividing and recombining columns. 

I have no idea who is behind [Find Latitude and Longitude](http://www.findlatitudeandlongitude.com/batch-geocode/) but it does a great job with small batches for free. 

The PostGIS Tiger geocodershould be unaffected by limits, but it's unclear to me whether it will geocode intersections without a zip code being provided. 

I think it is worth reaching out to the UC Berkeley Cartography and GIS Education (CAGE) Lab, to see if they will do the geocoding for you. 

## R
R is super powerful but the learning curve is super steep. If you're ready to get to know R, start by getting [RStudio](http://www.rstudio.com/). Seriously. Don't try to use R without it.  R's `ggmap` uses Google's geocoding API, which has a limit of 2500 queries per 24 hour period, but that is workable if you have some lead time. 

Here's a quick and dirty example:

    setwd('Path/to/Files')
    prek.sites <- read.csv('Pre-K_Sites.csv')
    prek.sites$fulladdy <- paste(prek.sites$Address, prek.sites$Boro, ', NY', prek.sites$ZIP)
    prek.sites <- cbind(prek.sites, geocode(prek.sites$fulladdy))
    write.csv(prek.sites,'PreK_geocoded.csv')


That worked just fine -- it added `lat` and `lon` columns to my data frame. NB. `paste()` is very similar to Excel or Calc's `=CONCATENATE()`

## Data Science Toolkit
If you've never installed a Python package before, take a look at my [CSVkit installation instructions](./Tutorial:-Installing-CSVKit). If you've never even used the command line, you might need someone who is game to help you find your way around.

I'll take a stab at `dstk` next time I have some addresses to geocode.
 
    pip install --user dstk