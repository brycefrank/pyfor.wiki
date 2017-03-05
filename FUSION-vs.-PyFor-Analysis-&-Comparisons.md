# Introduction

Pyfor and FUSION-LTK are two applications used two analyze LiDAR data in the context of forest resources. Pyfor is in early development, and intended to be an open source option for LiDAR data analysis using the Python programming language. Pyfor is currently under development by the author, Bryce Frank, and available as an open source package (MIT License). FUSION is developed and maintained by the United States Forest Service and available for public use. It is a robust tool for LiDAR analytics, and offers a multitude of functions not yet developed for Pyfor. Because FUSION is widely used in forest LiDAR analytics, it will be used in this document as a benchmark to assess the quality of Pyfor’s outputs on a sample LiDAR tile, and to provide a framework for future development goals for Pyfor.

# Study Area

The study area chosen for comparison was selected to provide a reasonably large LAS file for processing that was located in a familiar environment for the developer. A publicly available LAS tile was acquired from the USGS Earth Explorer website. The LAS tile is located on the coast of Washington state, approximately 20 miles south of Forks, Washington. Although ground based field data is not available, the location of the tile and orthophoto suggest that the area consists of relatively uniform and dense conifer forest, with various small harvest patches scattered throughout, and one mainline road that runs through the center of the tile.

| ID                            | WA_Olympic_Peninsula_2013_000191 |
|-------------------------------|----------------------------------|
| LiDAR Acquisition Date        | 2013-01-13                       |
| Projection                    | UTM Zone 10 N                    |
| Vertical Datum                | NAVD88                           |
| Center Lat & Long             | 47.6709832, -124.2588583         |
| Minimum Elevation (m)         | 105.69                           |
| Maximum Elevation (m)         | 268.46                           |
| Pulse Density (points per m2) | 5.94                             |
| Total Returns                 | 18,122,940                       |
| File Size                     | 495 MB                           |

[add photo]

# Analysis

Three major attributes of both applications will be compared. First, the different ground filter and bare earth models that each program produces will be compared by differences in elevation. Second, plot metrics derived from normalized plots (using their respective bare earth models) will be compared by differences in output. Finally, run times for the work flow of each application will be compared.

## Bare Earth Model Generation

An important step in forest resource analytics via LiDAR is the generation of the surface model used to delineate tree heights from a point cloud. FUSION’s GroundFilter and GridSurfaceCreate functions generate a bare earth model (BEM) from a LiDAR point cloud. According to the FUSION manual this filter is based off of linear prediction (McGaughey 2016). The commands used to create the FUSION BEM are listed below for reference:

```GroundFilter “fusionfilter” 10 “inputlas.las”```

```GridSurfaceCreate “grid” 1 M M 1 10 2 2 “fusionfilter”```

Pyfor uses a much simpler model that segments a point cloud into “bins” and classifies the minimum point in each bin as a ground point. For this specific case, a bin size of 10x10 meters was used. These ground points are then interpolated over a 1 meter grid using the cubic spline interpolation method. To prevent “interpolation clipping” additional points are assigned outside of the raster extent using a nearest neighbor algorithm and added to the ground point interpolation process.

[add figures]

Figure 3 demonstrates that the models tend to differ the most in areas with steep slopes and in steep draws. One factor that may contribute to this is the configuration of ground points in either method. The FUSION ground filter function finds points that are likely to be ground that are disperse, but clumped together. Pyfor finds one ground point per cell resulting in a relatively even distribution of ground points.

Many opportunities exist to improve Pyfor’s BEM functionality. One promising alternative is to integrate the package with MCC-LiDAR, a ground filter algorithm based on multi-curvature classification (Hudak 2016). This could be done by creating Python bindings for MCC-LiDAR (an open source licensed C++ command line application) and integrating those bindings into the Pyfor package. From a development standpoint, this has the disadvantage of adding another dependency to the package, but the advantage of allowing further options for the end-user. Additionally, Pyfor allows the end-user to supply their own BEM (in GeoTIFF format) if desired.

## Plot Metrics

Analysis of plot metrics using these two different Bare Earth Models reveals mixed results depending on the metric in consideration. Due to some processing restrictions at this time, only structural, non-return related metrics were considered.

One set of twenty “field plots” was cast randomly over the project extent area using ArcGIS, these plots were buffered to 35 meters. A host of metrics was ran using FUSION-LTK along with the FUSION generated BEM. A “ground threshold” height of 3 meters was used. The same metrics were ran using Pyfor, using the same threshold. To summarize the data, the Pyfor metrics were subtracted from the FUSION metrics for each plot, and then plotted in Figure 3 belw. Plots above the zero line suggest that Pyfor over-estimated the metric, plots below the zero line suggest the opposite.

[add figure]

As one might expect, the differences between the two metrics vary widely. Pyfor seemed to consistently over-estimate Z Maximum, Z Mode, Z Std Dev and Canopy Relief Ratio. Z Minimum, Returns above Mean and Returns above Mode were underestimated consistently. These results suggest that the simple BEM in Pyfor described above tends to underestimate the BEM used in FUSION.

Although these results are preliminary, it still suggests that the method used to generate the BEM in Pyfor may be inadequate for some purposes and for some forest types. As development progresses, more rigorous BEM generation methods should be considered as additions to the package. This need is further emphasized when individual plot point clouds from Pyfor are examined visually. Pictured in Figure 4, one can see the irregular ground surface after normalization in the Pyfor plot, compared to the flatter surface of the FUSION plot.

[add figure]

Of no small importance, the count of the number of returns between FUSION and Pyfor is exactly the same. This suggests that the clipping process used in Pyfor is appropriate if FUSION is to be used as a benchmark. In addition, percentile metrics and mean Z were fairly balanced.

## Run Time


One of the major development challenges that lays ahead for Pyfor is improving processing efficiency. This was treated as a secondary objective during development, since many opportunities for increasing processing speed exist externally and in addition to the structure of the package itself. Even still, it is an important part of LiDAR data processing, and should be included in comparing these two packages.

Speed tests were ran on a Dell Optiplex 960 with 8 GB of RAM and an Intel Core 2 Quad CPU (Q9650) at 3 GHz running Windows 7 64-bit for both applications. Although the processes are slightly different in name for both applications, they are grouped together below in a way that makes sense for a typical processing workflow. Plot metrics computations were left out as they made up only a marginal amount of time compared to other work flow components. The same study area and plot set (20 plots) described in section one were used as the LAS tile.

[add table]

Total run times are comparable for both applications. Plot clipping stands to be the process most improved with Pyfor, which could be easily attainable by using available packages rather than the “hand made” clipping function currently in use. It is not surprising that Pyfor outperformed the Ground Filter + BEM step because it classifies far fewer points as ground using its simpler model. However, one exciting outcome is the immense speed advantage in elevation normalization Pyfor has over FUSION. The results for this are comparable, as both processes used 1-meter DEMs as the ground surface and normalize all points in the point cloud.

# Future Development Objectives

Considering the above information, it is clear that Pyfor is still a tool that needs work, but functionality is in place. Below is a list of areas to focus on in order of priority as development progresses beyond the scope of the independent study.

1.	Testing: An important part of software development is designing a separate testing script and data set that contains known values. Every time a major portion of code is modified, the new version of the package is “tested” using these functions and data before the code is committed. This increases the appropriateness of updates and minimizes the chances of including “destructive” code that may introduce error. These data sets are usually small and lightweight, meant only to check that the package functions still produce accurate results. This is the highest priority as it ensures a cleaner and more efficient development process moving forward.

2.	Setup Script: If Pyfor happens to extend into the realm of viable free options for LiDAR processing, it will be because it has an easy to use setup process. Currently, Pyfor depends upon a multitude of Python packages, most of which are fairly standard, but some required specific edits to guarantee functionality. A setup script would free the end-user from handling these packages themselves.

3.	Tutorials & Documentation: As the package begets a more cohesive workflow, documentation and tutorials should be written up for end-users to do basic data processing tasks.

4.	Larger Datasets: Pyfor was developed using a small 500mb las tile to streamline the coding process. Functionality for handling multiple tiles and field plots across multiple tiles should be integrated. Handling these issues will likely require an increase in processing efficiency as well.

5.	More BEM Options: Forest metrics derived from LiDAR data that are dependent on elevation can only be as good as the underlying bare earth model. Three distinct options exist that could be implemented into the Pyfor stack: FUSION’s very own ground filter option is a simple .exe file that could be executed within Pyfor, MCC-LiDAR (mentioned previously) is a C++ application that could be integrated, and one open-source cloth simulation method is available on GitHub with an open-source license.

6.	Spread the Word: Pyfor will be stronger with more developers. For example, people with expertise in fast computational languages (like C, C++, FORTRAN, etc) could help speeding some of the processes since Pyfor depends on packages with APIs for these languages. 

