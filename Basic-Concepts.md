#### Definition 1.  
A study area is a finite two dimensional rectangular area in Euclidean space. A study area S can be represented by its sizes in x and y directions, namely S = (size<sub>x</sub>, size<sub>y</sub>). The area of S is denoted by area(S) = size<sub>x</sub> x size<sub>y</sub>.  

#### Definition 2.   
An activity set is a collection of activities in the study area, each of which is represented by a spatial location indicated by a pair of coordinates (x, y).  

#### Definition 3.   
An ellipse is mathematically defined as a curve surrounding two focal points such that the sum of the distances to the two foci is constant for each point on the curve [16]. Each ellipse has two axes, a major axis a and a minor axis b. The major axis is the line segment corresponding to the largest distance between antipodal points on the ellipse, while the minor axis is the line segment corresponding to the shortest distance crossing the ellipse. A circle is a special case of ellipse that a = b.  

#### Definition 4.   
A standard ellipse (SE) is an ellipse that follows the standard form of equation of ellipses, which is ![formula1](https://github.com/SpatialUMN/EllipticalHotspots/blob/master/images/formula1.PNG) where r<sub>x</sub> represents the x-radius,r<sub>y</sub> represents the y-radius, and (c<sub>x</sub>, c<sub>y</sub>) represents the center which is located at the middle of the two foci. In other words, the line segment connecting an SE's two foci is parallel to the x or y axis. In this paper, we use SE = (c<sub>x</sub>, c<sub>y</sub>, r<sub>x</sub>, r<sub>y</sub>) to uniquely represent a standard ellipse. The area of SE is π x r<sub>x</sub> x r<sub>y</sub>.  

#### Definition 5.   
A precision, denoted by δ (> 0), indicates the discretizing resolution of the continuous parameter space of standard ellipses. Given a δ, center coordinates c<sub>x</sub> and c<sub>y</sub> are enumerated as ![formula2](https://github.com/SpatialUMN/EllipticalHotspots/blob/master/images/formula2.PNG) while radii r<sub>x</sub> and r<sub>y</sub> are enumerated as ![formula3](https://github.com/SpatialUMN/EllipticalHotspots/blob/master/images/formula3.PNG) Note that the minimum radius is 3/2 δ.  

#### Definition 6.   
The Log likelihood ratio (logLR) [11] is a measure of the concentration of activities within a specic area, which is used as the test statistic. Since published, it is a commonly accepted density measure in spatial hotspot analysis (e.g., [10] [14]). Given a standard ellipse SE and a study area S, the equation of the log likelihood ratio is:![formula4](https://github.com/SpatialUMN/EllipticalHotspots/blob/master/images/formula4.PNG) , where a<sub>SE</sub> is the number of activities inside SE, |A| is the total number of activities, B = area(SE)/area(S) x |A| is the expected number of activities inside SE.![formula5](https://github.com/SpatialUMN/EllipticalHotspots/blob/master/images/formula5.PNG) is
an indicator function to filter out the cases where a<sub>SE</sub> ≤ B.   
An illustrative example of the definitions is shown in Figure 3. A study area with the size of 5x4 contains 20 activities.
A standard ellipse centered at (2.5, 2) with an x-radius of 1.5 and a y-radius of 1 covers 11 points. For this SE, B = [π x 1.5 x 1 /  (5 x 4) ]x 20 = 4.71. Thus, the logLR of this SE is ![formula6](https://github.com/SpatialUMN/EllipticalHotspots/blob/master/images/formula6.PNG)   

![fig3](https://github.com/SpatialUMN/EllipticalHotspots/blob/master/images/fig3.PNG)  

>[10] M. Kulldorff. Satscan user guide for version 9.4. http://www.satscan.org/cgi-bin/satscan/register.pl/SaTScan_Users_Guide.pdf?todo= process_userguide_download.  
[11] M. Kulldorff. A spatial scan statistic. Communications in Statistics-Theory and methods, 26(6):1481-1496, 1997.  
[14] D. B. Neill and A. W. Moore. Rapid detection of significant spatial clusters. In Proceedings of the tenth ACM SIGKDD international conference on Knowledge discovery and data mining, pages 256-265. ACM, 2004.