This page illustrates the basics for using the blurred streamlines representation introduced in [this paper](https://doi.org/10.1016/j.media.2024.103101).

The method addresses a fundamental limitation of standard tractograms: **high redundancy among streamlines**, which affects both results interpretation and computational efficiency.  
This novel representation is as *accurate* as state-of-the-art methods despite using *less than 10%* of the input streamlines, thus significantly decreasing the computational complexity of filtering algorithms as well as storage requirements of the resulting reconstructions.

> [!NOTE]
> The blurred streamline representation is compatible with all the extensions of COMMIT (i.e., also COMMIT2).

> [!IMPORTANT]
> The blurred streamlines representation has been introduced in version 2.0.0 of COMMIT, so older versions are not compatible. The list of changes and updates can be found [here](New_features).  



# Motivation  

Modern tractography pipelines often generate **millions of streamlines** to reconstruct as many true connections as possible. Despite improving sensitivity, this approach increases the number of false positives and introduces **redundancy** in the dataset. 

![Blur motivation](images/blur_motivation.png)

The fact that many streamlines represent **similar or identical anatomical trajectories** negatively impacts the performance of filtering methods based on linear systems. Indeed, these microstructure informed tractography methods encode the potential signal contribution of each streamline as a **separate column** of the linear operator.  
From a mathematical point of view, this redundancy introduces **collinearity** in the model, making the problem *ill-posed*. As a result, the estimated weights can vary substantially even in response to very small perturbations in the input data (e.g., measurement noise).  
To give a simple example, consider a white matter pathway with an actual signal contribution equal to 1: if this pathway is represented by 100 streamlines, there are *infinitely many combinations* of streamline weights whose sum equals 1. 



# Main steps

The procedure for using the blurred streamlines representation consists of two main steps:

![Blur steps](images/blur_steps.png)

1.  **Redundancy reduction**  

    Streamlines with similar trajectories are grouped together using **clustering**. In this way, clusters represent bundles of geometrically similar fibers, and *redundant trajectories* are identified and replaced by a single representative streamline.

    When importing the tractogram with `trk2dictionary.run()`, streamlines are clustered based on their average Euclidean distance using the threshold specified with the parameter `blur_clust_thr` (in mm).  
    Moreover:

    - if `blur_clust_groupby` is specified, anatomical information from a NIfTI image containing cortical/subcortical gray matter parcellation is used to group streamlines connecting the same pair of regions. Clustering is then performed within each group using parallel computation, significantly speeding up the process (*fast*).
    - if `blur_clust_groupby` is not set, clustering is performed on the whole-brain tractogram in a single thread (*slow*).

    > [!NOTE]
    > This step can be skipped if the input tractogram has already been clustered using other software (e.g., [DIPY](https://dipy.org) or [DICElib](https://github.com/dice-lab-vr/dicelib)).

    > [!IMPORTANT]
    > Since the purpose of this clustering step is only to remove highly similar streamlines, we recommend using a relatively small threshold value (e.g., ~2.0–2.5 mm for HCP data, based on empirical observations).


2.  **Spatial blur of signal contributions**

    Each remaining streamline is then converted into a **blurred representation**.  
    This means that the corresponding signal contribution is no longer limited to the voxels directly traversed by the streamline, but is *smoothly distributed* to adjacent voxels in order to approximate, in a compact way, the volume originally covered by the redundant streamlines (panel A in the figure below).

    ![Blur extent](images/blur_extent.png)

    The radius of the tubular structure representing the blurred streamline, as well as the scaling of its contribution (panel B in the figure above), is controlled by two parameters in `trk2dictionary.run()`:

    - `blur_core_extent` (in mm)  
        Defines the radius of the *central* region of the blurred streamline, corresponding to the area where the original redundant streamlines were concentrated. Within this region, the signal contribution is assumed to be uniform and maximal, defining the main support of the streamline. 
    - `blur_gauss_extent` (in mm)  
        Controls the width of the Gaussian decay outside the core region, determining how smoothly the contribution *decreases with distance* from the center.

    > [!TIP]
    > We recommend setting `blur_core_extent` similar to the clustering threshold used in step 1 and `blur_gauss_extent` between 50% and 100% of the voxel size.

    Additional parameters allow finer control of the blur, i.e., `blur_spacing` (sampling resolution) and `blur_gauss_min` (minimum Gaussian weight).
    For most use cases, the **default values** of these advanced parameters are sufficient.
