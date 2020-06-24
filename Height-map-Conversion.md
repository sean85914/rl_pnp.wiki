Given a point set **P<sup>camera</sup>** retrieved by the camera  
<img src="https://imgur.com/3IN0PG3.jpg"/>  
where each point is represented as  
<img src="https://imgur.com/4vIybIm.jpg"/>  
which includes both **position** w.r.t. camera coordinate and the **color information**.    
  
With the transformation matrix obtained by **hand-eye calibration**, we can transform the point set into arm coordinate, expressed as **P<sup>arm</sup>**
<img src="https://imgur.com/7s9FtKd.jpg">   
We defines the workspace in arm coordinate  
<img src="https://imgur.com/jG0kryO.jpg">  
and gets the subset of P<sup>arm</sup>, denoted as **P<sup>workspace</sup>**  
<img src="https://imgur.com/JYf6wcZ.jpg">  
For each point in **P<sup>workspace</sup>**, we can compute the re-projected index with  
<img src="https://imgur.com/SzZAUaN.jpg">  
and set the pixel at **(u, v)** as **(r, g, b)** and **z-z<sub>min</sub>** for color and depth height-map, respectively, and build the mapping between **(u, v)** and <br> **(x, y, z)**.

For pixel that does not contain a corresponding point, we simply leaves black (i.e., **r=g=b=0**) and **zero height** for color and depth height-map.

The conversion is illustrated as the following
<img src="https://github.com/sean85914/rl_pnp/blob/master/src/grasp_suck/img/conversion.png">

- Related Code

  - [Get P^{workspace}](https://github.com/sean85914/rl_pnp/blob/master/src/visual_system/src/pc_transform_two_cams.cpp#L258)
  - [Convert Point Cloud to Images](https://github.com/sean85914/rl_pnp/blob/master/src/grasp_suck/src/utils.py#L91)
