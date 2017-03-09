# IIHS Project report - Phase I

**Description:** Automated aggregation of daily news feeds related to Sanitation and Water in Tamil and English from print media with presence on the internet from all / some websites as mentioned in IIHS contract - Annexure A 

Workflow process to automate the aggregation of the feeds is to 
1. Collected available feeds provided by the news sources, 
2. Find feeds by studying page metadata where possible when a source is not announced by the news sites, 
3. Create feed sources based on news article patterns when news feeds are not provided by the news sites, and 4. Declare some sites are rogues when it is very hard to figure out a pattern of news articles. 

 [See Annexures KMNW1 page3]

Total Tamil Magazine and News sources - 37 [4, 33]
Total English Magazine and News sources - 53  [10 , 43]
Total - 90 online sources 

We have identified 50 as published sources and by studying the metadata (1 and 2 above) and 40 will need to generating feeds based on patterns of which we have programmatically created feeds for 6 (3 above). Details below:

## Create a Sources library for IIHS needs in News rack
A separate library of sources will be configured for IIHS needs, which can be extended later as required. The latest version is at http://newsrack.in/file/display?file=iihs_sources_v3
Found official rss feed for 50 Tamil and English sources

## Generate RSS feeds for sources without official feeds   <in progress>
Crawlers needs to be written and updated in Newsrack to update the sources as required by IIHS. Below is the statistics

Tamil Magazine and News sources without RSS - 15
English Magazine and News sources without RSS - 25
Total - 40 sources without official RSS feed 
https://docs.google.com/spreadsheets/d/1mfrv37_GQFOCDJ3HJrPvcjcOqCINpgyhhbRY8FKt7BU/edit#gid=1302930402

## Filtering and classification 
A document with categorized keywords was shared, which is used for current testing and iterations. 
http://newsrack.in/file/display?file=iihs_feeds_v3
<Needs continuous iteration from IIHS team, will be covered during the support period>

## Gather requirements for media monitor curation workflow for Phase II
Spoke to Anushya and Robin to understand the Media Monitor work flow. A brief of which is documented in the below doc and Testing is carried out in the format outlined. 
https://docs.google.com/document/d/1Q5MmdnwqP3Wllqfv5CPUgKH9uftQD6ItKZ4pPGRCips/edit



## Testing and iteration
Continuous testing and iteration for sources configured with the available categorized keywords. 

Version 1: The prioritized news papers list was configured in news rack. 10 English and 5 Tamil news sources
Sources: http://newsrack.in/file/display?owner=khushpreetk&file=iihs_sources
Feeds: http://newsrack.in/topics/servelots/iihs_feeds
Testing by Anushya and Robin https://docs.google.com/document/d/1SIJs615T4cyuhkHj3G0Nb_yEOY5o-ig_wCDBRdwIo_o/edit
Version 2:  Further, Other News sources with official RSS feeds was configured in Newsrack and released for testing.
Source: http://newsrack.in/file/display?file=iihs_sources_v2_deprecated
Feeds: http://newsrack.in/topics/servelots/iihs_feeds_v2
Internal testing by Newsrack team https://docs.google.com/spreadsheets/d/18tDE93FHGppfbSJ1m4BJehbXQRqYbga5KspCe0Qu_5Q/edit#gid=0
Version 3: An online service was used to generate RSS feeds for sources without official feed. http://rssa.at
Source: http://newsrack.in/file/display?file=iihs_sources_v3	
Feeds: http://newsrack.in/topics/servelots/iihs_feeds_v3
Below is a formatted testing report from Anushya @ IIHS https://docs.google.com/spreadsheets/d/1HS_PrSXDY-SQGZkhg5WiN7vTrjwLJ446ZqyHJSNnxAM/edit#gid=828143222
Version 4: Last round of Testing within contract period, with objective to confirm all requested 90 sources configuration*
Generate RSS feeds for sources without official feeds, using newsrack crawlers for both tamil and english sources. Estimated delivery time - 15-02-2017

**Summary:** 
Test case - News sources for 08-02-2017 for Issue Rivers
44% - Relevant articles
36% - Irrelevant: Continuous iteration from IIHS team required for the filtering and classification for the categorized keywords during the support period. Meanwhile, User can delete irrelevant articles after signing in to Newsrack. 
20% - Missed - articles not pulled in Newsrack: Most probable due to issues with configuring sources and/or sources not mentioned in contract. Ex: Firstpost, 
5% - without Location - will be elaborated in next phase
Bugs with configuring sources is at https://github.com/janastu/IIHS-TNUSSP-feed/issues?q=is%3Aissue+is%3Aopen+label%3Abug 

<This section will be extended during Support period>

Important Links:
Newsrack User guide: http://newsrack.in/help/user-guide
Issue tracking: https://github.com/janastu/IIHS-TNUSSP-feed/milestone/2


Reference:
https://docs.google.com/a/servelots.com/document/d/1OUYh5V6SzyZZMYiZf4daDjTYPu6oFjLEdyAypNBwzwo/edit?usp=sharing
