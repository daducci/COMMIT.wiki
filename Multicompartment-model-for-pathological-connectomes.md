This tutorial illustrates the basics to begin dealing with lesions to reproduce results as in [(Bosticardo et al., 2023)](https://github.com/daducci/COMMIT/wiki/Credits#A-multi-compartment-model-for-pathological-connectomes).

> [!IMPORTANT]
> COMING SOON! ;-)

<!-- This tutorial uses the same [tractogram](files/demo01_fibers.tck) as the [Getting Started](Getting-started) tutorial:

Then, **download into the same folder** the following file:

- [`lesion_mask.nii.gz`](files/lesion_mask.nii.gz): binary mask that defines the position(s) of the lesion(s).
- [`scalar_map.nii.gz`](files/scalar_map.nii.gz): intra-axonal density map computed using Spherical Mean Technique ([Kaden et al., 2016](https://doi.org/10.1016/j.neuroimage.2016.06.002)) with simulated lesions.

## Initialize COMMIT and import the data

```python
import commit
commit.setup() # NB: this is required only the first time you run COMMIT

# Load the tractogram
from commit import trk2dictionary
trk2dictionary.run(
     filename_tractogram      = 'tractogram.tck',
     filename_lesion_mask     = 'lesion_mask.nii.gz',
     fiber_shift              = 0.5,
     ndirs                    = 1
)

# Set parameters
mit = commit.Evaluation()

# Load the myelin data
mit.load_data( 'scalar_map.nii.gz' )
```

Now the data are loaded and you are ready to perform COMMIT accounting for lesions:

```python
# Set model and generate the response functions
mit.set_model( 'ScalarMap' )
mit.generate_kernels( regenerate=True )
mit.load_kernels()

# Load dictionary and buid the operator
mit.load_dictionary( 'COMMIT' )
mit.set_threads()
mit.build_operator()

# Fit model to the data
mit.fit( tol_fun=1e-3, max_iter=1000 )
mit.save_results(do_reweighting=True)
```

Once the fitting has converged, the estimated contributions of each streamline accounting for lesions can be found in the file `COMMIT/Results_ScalarMap/streamline_weights.txt`. This text file contains one row per streamline, where the weights of **streamlines passing through lesions** have been **rescaled** accordingly. You can use this information in your standard analysis pipeline to evaluate, for example, connectivity while taking lesions into account. -->