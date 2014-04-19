Geocoding is the process of matching individual addresses to latitude/longitude points that can be mapped. 

If you're using CartoDB to map points (rather than shapes), you're guaranteed to hit the cap on their free geocoding service. Honestly, if you have the money, their [rates are competitive](https://cartodb.com/terms#geocodings) and you should go ahead and pay for their excellent services. If, however, you don't have the money, or you didn't realize you should be rationing your requests until it was too late, all is not lost.

This is a rough round up of options. I'll be expanding it as I have a chance to test them out.

## Promising rumors
R's ~~ggplot~~ ggmap package [does geocoding](https://stackoverflow.com/questions/18456075/how-can-i-batch-geocode-street-addresses-from-a-csv-file-in-to-r).    

The [Data Science Toolkit](http://www.datasciencetoolkit.org/developerdocs#street2coordinates) includes a geocoder. [Mapbox has a tutorial](https://www.mapbox.com/blog/mapping-google-doc-spreadsheet/) that comes highly recommended. 

Texas A&M has a [free service](http://geoservices.tamu.edu/Services/Geocode/), but I haven't tried it yet.

Luke Peterson wrote an [excel module](https://github.com/lukewp/dstk_excel) that he uses.  

[GOAT](http://a030-goat.nyc.gov/goat/userguide.aspx#f1b)???

## R
R is incredible (and if you're thinking of digging into it, get RStudio!). `ggmap` uses Google's geocoding API, which has a limit of 2500 queries per 24 hour period, but that is workable if you have some lead time. 

Here's a quick and dirty example of what I just did:

    setwd('Path/to/Files')
    prek.sites <- read.csv('Pre-K_Sites.csv')
    prek.sites$fulladdy <- paste(prek.sites$Address, prek.sites$Boro, ', NY', prek.sites$ZIP)
    prek.sites <- cbind(prek.sites, geocode(prek.sites$fulladdy))

That worked just fine -- it added `lat` and `lon` columns to my data frame. `paste()` is very similar to Excel or Calc's `=CONCATENATE()`

## Data Science Toolkit
If you've never installed a Python package before, take a look at my [CSVkit installation instructions|Tutorial: Installing CSVKit]. If you've never even used the command line, start with [Zed Shaw's tutorial](http://cli.learncodethehardway.org/book/)

I don't have root on my computer, so here's what I did:
 
    pip install --user dstk