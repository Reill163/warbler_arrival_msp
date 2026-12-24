# warbler_arrival_msp
This repository contains code and an infographic using the graphs produced from data showing observations of warblers in spring in the MSP metro area, Minnesota.

#### Spring Warblers: First Sightings in the MSP Metro Area from 2011 to 2015

This code uses citizen science data from the Global Biodiversity Information Facility to create plots of reported sightings for six warbler species of interest. A function called "early_warblers" pulls the first 500 observations from an area around the Twin Cities (Minnesota), defined by latitude and longitude (44.75 - 45.25 & -93.50 - -93.00) , for 2011 to 2025, for days from April 20 to May 8. This date range includes the first sightings in all years from 2011 to 2025 for all six warbler species. The function also selects just the columns needed for analysis and converts the date column to the date format in R.

The function input is the taxonomic usage key, created farther down in the code, which identifies the species for which to retrieve observation data.

The code then creates a graph of reported sightings in facet wrap format with a separate plot for each species.

Finally, there is code to make an outline map of Minnesota with a box highlighting the defined area of interest from which observations are shown. 

Data are available at <https://www.gbif.org>

These are citizen science data, and they are not controlled for person-hours of observation. Thus, it is not possible to tell from this data alone if warblers actually migrating earlier, perhaps due to climate change, or if we are we simply spotting them sooner due to more people observing and reporting. Birding has gained in popularity in recent years; reporting apps have also become commonplace: participation in eBird, one of the largest such biodiversity reporting projects, has increased about 20% annually (https://ebird.org/about). However, it is still interesting and useful to know that some warbler species are migrating (and thus passing through the Twin Cities) earlier in the year than older data reflects. 
