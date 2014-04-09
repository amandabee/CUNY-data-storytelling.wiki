Geocoding is the process of matching individual addresses to latitude/longitude points that can be mapped. 

If you're using CartoDB to map points (rather than shapes), you're guaranteed to hit the cap on their free geocoding service. Honestly, if you have the money, their [rates are competitive](https://cartodb.com/terms#geocodings) and you should go ahead and pay for their excellent services. If, however, you don't have the money, or you didn't realize you should be rationing your requests until it was too late, all is not lost.

This is a rough round up of options. I'll be expanding it as I have a chance to test them out.

## Promising rumors
R's ggplot package [does geocoding](https://stackoverflow.com/questions/18456075/how-can-i-batch-geocode-street-addresses-from-a-csv-file-in-to-r).    

The [Data Science Toolkit](http://www.datasciencetoolkit.org/developerdocs#street2coordinates) includes a geocoder. 