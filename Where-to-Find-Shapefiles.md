To make a (web-based) map you need either a file that defines the outlines of the shapes in the map (state boundaries are shapes, as are zip codes -- they're both "polygons") or the latitude and longitude of each point on your map.

There are two file types that you'll encounter. A "Shapefile" is actually a .zip of a handful of different database files. A "KML" is a single file in Google's mapping format. 

## Finding Shapefiles (and KML files)

Things to try: 
+ [Google Fusion Table search](http://www.google.com/fusiontables/search)
+ [GeoCommons](http://geocommons.com/)
+ [CartoDB's Common Data](https://cunydata.cartodb.com/dashboard/common_data)
+ [Census.gov](https://www.census.gov/geo/maps-data/), especially [Tiger](https://www.census.gov/geo/maps-data/data/tiger.html). 

[CUNY's research center](http://researchcenter.journalism.cuny.edu/digital-maps-database/) maintains some though the database is not kept up to date, so always look for the source URL. 

### International

World Boundaries: http://geocommons.com/overlays/5603

### National

US State Boundaries: http://geocommons.com/overlays/21519

### Local

#### SF Bay Area
There are good data portals for San Francisco, Oakland, Alameda County: they all include shapefiles.

[Transbase](http://transbasesf.org/transbase/) is a great round up of San Francisco data, provided by the Department of Public Health. 

#### NYC

[NYC's data portal](https://nycopendata.socrata.com/) includes lots of curious and obscure data sets including things like shapefiles for NYC BIDs.

https://github.com/jweir/nyc-gov-data/blob/master/data/nyc_data_sets.markdown

## Finding lat longs:
Play with what happens when you right click in a Google map and select "What's Here" and ... there's a whole [Beocoding Tip Sheet
](./Tip-Sheet:-Geocoding) on this wiki.

# Using Shape Files in Carto
In CartoDB, you have to use some SQL to join a data table to a table with polygons in it. 

Here's one example of my query. I have two tables, one called `births2010` and the other `nycd` -- the latter is my shapefile. Both have a column called `borocd` (in `births_by_cd` I used `=CONCATENATE()` to make that column out of two columns, one with the boro code, the other with the district 
number.

    UPDATE births2010
    SET the_geom =  nycd.the_geom
    FROM nycd
    WHERE nycd.borocd = births2010.borocd


# See Also
[Where to Find Data](Where-to-Find-Data) | [Search Strategies](Search-Strategies-that-work-pretty-well)

## Jump in!
This page is a wiki. All you need is a Github account and you can add to it!