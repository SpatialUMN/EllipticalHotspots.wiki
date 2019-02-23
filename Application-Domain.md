Hotspot detection is important to many fields, such as criminology, transportation engineering, and epidemiology, etc. For example, in environmental criminology, Crime Pattern Theory states that most crimes spread from an anchor point and diffuse within a radius, forming a circular hotspot pattern [4]. Detecting crime hotspots may help law enforcers deploy their resources more efficiently.   
In the field of transportation engineering, detection of pedestrian fatality hotspots can help domain experts find areas lacking proper street design (e.g., roads where vehicles and pedestrians are not well separated), which is a major cause of pedestrian fatalities [8].  
A good hotspot detection algorithm should be able to do
three things:  
(1) Find existing hotspots. This is the key task in hotspot detection since any hotspot could be valuable from a domain
perspective. In this paper, we enumerate all possible ellipses under a required precision in the finite study area to avoid missing existing hotspots.  
(2) Eliminate chance hotspots. Some dense areas can be formed by chance. Such chance hotspots may lead to serious consequences in real world settings, such as waste of money and people force. In this paper, we use statistical
significance test to eliminate chance hotspots.  
(3) Find hotspots in generalized shapes. In the real world, activities often do not diffuse isotropically, but rather in
preferred directions. Therefore, it cannot be assumed that hotspots are always circular. According to environmental
criminology, for example, diffusion of crimes is faster along the directions of highways and major roads which usually
have denser and faster flow of population. Here, we detect elliptical hotspots which do not assume the isotropy of activity diffusion.

> [4] P. J. Brantingham and P. L. Brantingham. Environmental criminology. Sage Publications Beverly Hills, CA, 1981.  
[8] M. Ernst, M. Lang, and S. Davis. Dangerous by design: Solving the epidemic of preventable pedestrian deaths. 2011.