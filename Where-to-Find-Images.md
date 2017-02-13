(especially royalty free ones)

Read up on what [Creative Commons licenses](http://creativecommons.org/) mean and don't mean. Did you find a photo on the internet that you're interested in using? [Find out who took it](http://craft-ii.tumblr.com/post/83511431525/shihlun-a-fire-burns-in-the-bronx-while-local). Just because a photo isn't licensed for reuse, that doesn't mean you can't ask.

#### Photos 

* [Wikimedia Commons](http://commons.wikimedia.org/wiki/Main_Page)(their [Reuse Guide](http://commons.wikimedia.org/wiki/Commons:Reusing_content_outside_Wikimedia) is useful)
* [Flickr's Commons](https://www.flickr.com/commons/institutions/) includes quite a few public archives. 
** Their [Public Domain](https://www.flickr.com/groups/public/pool/) pool looks polluted, but they may clean it up. 
* [PingNews](https://www.flickr.com/photos/pingnews/sets/72157594360945059/) a great Flickr pool of archival photos
* [New York Public Library](http://digitalgallery.nypl.org/nypldigital/index.cfm)
* [Smithsonian Archives](http://siarchives.si.edu/collections)
* [Museum of the City of New York](http://www.mcny.org/?q=collections)
* [Library of Congress American Memory Project](http://memory.loc.gov/ammem/index.html)
* [Ibiblio](http://www.ibiblio.org/wm/paint/) has a thorough but clunky archive of images of artworks that are in the public domain. 
* [Free Images](http://www.freeimages.com/index.phtml) is a free stock photo library
* [Morgue File](http://www.morguefile.com/archive) is a free stock photo library

#### Searches
* [Google's advanced image search](https://www.google.com/advanced_image_search) lets you specify the terms.
* [Flickr advanced searches](https://www.flickr.com/search/advanced/?q=bronx%20fire)
* [Metropolitan Museum Archives](https://ccsearch.creativecommons.org/?search_fields=title&search_fields=tags&search_fields=creator&providers=met) are available through their [Open Access Policy](http://www.metmuseum.org/about-the-met/policies-and-documents/image-resources)


#### Clipart and Vector Graphics
I have a long list of open and/or royalty free clipart on my [Pinboard](https://pinboard.in/u:amanda/t:clipart/) account. 

* [RiniArt](http://riniart.org/mainframe.php?s=6) is a great repository of illustrations. 
* [Open Clip Art](http://openclipart.org/) is just that
* [Radical Graphics](http://www.radicalgraphics.org/) 

* [Background Patterns](http://squidfingers.com/patterns/)

### Stay Organized
Figure out your system and stick to it, but make sure that you have adequate metadata for your images, that you know who to credit and what the terms of reuse are. 

I use [ExifTool](https://en.wikipedia.org/wiki/ExifTool) to add comments and credit directly to each [image's metadata](https://en.wikipedia.org/wiki/Exif). Example:

    exiftool -Credit="Ricardo Nelson ricardonelson.com/" -Comment="Original URL: https://www.flickr.com/photos/abcnoriogala2011/5748079010/"  Dropbox/Photos/Myself/no_rio_gala.jpg 

Once I run that command, if I run `exiftool Dropbox/Photos/Myself/no_rio_gala.jpg` I can see that my comment and credit are included in the photo's metadata. If you're not a fan of the command line, keep a text file with the information you need in it. 

