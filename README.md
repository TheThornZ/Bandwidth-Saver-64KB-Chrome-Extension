I built a custom Chrome extension that reduces image bandwidth by using HTTP Range requests to partially load progressive & baseline JPEG images. Instead of downloading the full image, the extension grabs only the first chunk of data—often enough for a recognizable blurry preview—saving real bandwidth while keeping pages usable.
Tested live on Wikipedia, with measurable data savings confirmed in Chrome DevTools using 206 Partial Content responses.

Please note this is still in progress. I want to add a slider tools as well as get progressive and baseline options working. 

How to try and install:
download file off github & unzip folder somewhere
goto chrome extensions/Manage extensions
toggle on developer mode
load unpacked 
select folder
