We compare the output quality of SatScan [10] and FastEHD on a real-world crime dataset shown in Figure 8(a). This dataset [6] contains 3181 crime records of unarmed robbery that occurred in the downtown area of Denver, Colorado. The SatScan algorithm was run with a continuous Poisson process. The precision of FastEHD algorithm was set to 1/200 of the longitude range of the study area. Maps were prepared using QGIS'OLP [1].  

With a p-value threshold of 0:01, SatScan finds 3 circular hotspots, shown in Figure 8(b). Meanwhile, FastEHD detects many elliptical hotspots, only 4 of which are shown in Figure 8(c). We selected these hotspots by the locations of their centers, one for each quarter of the study area from left to right. Visually comparing the hotspots with the highest log likelihood ratio (in the middle) from SatScan and FastEHD, we can see that the bottom left part in the elliptical hotspot contains a large density of activities that are not in the circular hotspot by SatScan. Quantitatively, the elliptical hotspot has a higher log likelihood ratio (i.e.,1000.86) than the circular hotspot (i.e., 958.68).  

![figure8](https://github.com/SpatialUMN/EllipticalHotspots/blob/Naive-Approach/images/fig8.PNG) 

FastEHD also discovers 2 hotspots with high log likelihood ratios missed by SatScan (leftmost and second right most).
We find these areas reflect the high crime densities along US-287 and East Colfax Avenue, respectively. The reason
behind them may be interpreted by domain experts (e.g., law enforcers, transportation engineers). It is possible that
these major roads are easy escape routes for criminal for some reason (e.g., large number of brunch roads, lack of surveillance).  

Moreover, although the rightmost hotspot detected by FastEHD and the rightmost hotspot detected by SatScan have similar centers, However, the hotspot by FastEHD has a higher log likelihood ratio because it eliminates the white space above and below it. By contrast, these areas are considered as part of the hotspot by SatScan.

> [1] Open street map. https://www.openstreetmap.org/.  
[6] D. P. Department. 2015 crime statistics and maps. http://www.denvergov.org/PoliceDepartment/CrimeInformation/CrimeStatisticsMaps/tabid/441370/Default.aspx.  
[10] M. Kulldor. Satscan user guide for version 9.4. http://www.satscan.org/cgi-bin/satscan/register.pl/SaTScan_Users_Guide.pdf?todo=process_userguide_download.