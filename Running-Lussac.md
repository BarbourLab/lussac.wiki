There are two ways of using Lussac: either writing your own `params.json` configuration file, to fully customise the automatic post-processing, or use one of the provided `params.json` given in the 'params_examples' folder (note that you **must** still supply the data paths in the `recording` section).

Once you have correctly filled in your `params.json`, you can go to the lussac main folder (make sure you are in the right python environment) and type in the command:
```bash
python main.py path/to/params.json
```

## The structure of `params.json`

The file `params.json` contains all of the Lussac parameters that you can modify to control your custom electrophysiological analysis. It is divided into 4 sections:

 - `recording`: containing the necessary information for Lussac to read your electrophysiological recordings.
 - `spike_sorting`: containing the information for Lussac to automatically run the spike sorting algorithms without you having to run them separately.
 - `phy_folders`: containing the paths to the phy output folders if you have already run the spike sorting algorithms separately. (if Lussac ran a spike sorting algorithm, then the output is automatically appended to this list).
 - `post_processing`: containing the information required for Lussac to run your desired post processing and merge the outputs.

If you are using one of the provided `params.json`, then you will **need** to update the `recording` section so that Lussac can understand your data. The other sections can be left unmodified, or you can adjust them to your preferences.

More in-depth information about each section is given later.

## The `json` language

`params.json` is written in [JSON](https://en.wikipedia.org/wiki/JSON), a popular and open file format that has the advantage to be human-readable (even with little programming experience) and easily translated to Python.

Curly brackets in JSON are translated to a `dict` in python, and since any JSON file starts with main curly brackets, its content will be formatted as a `dict` in python.
Hence, the two following codes (in json and python) are equivalent:
```json
{
	"key1": {
		"foo": "bar",
		"index": 4
	},
	"key2": true,
	"key3": 3.141592653589793
}
```
```python
dict(
	key1=dict("foo": "bar", "index": 4),
	key2=True,
	key3=3.141592653589793
)
```

 - You can type in `$PARAMS_FOLDER` anywhere, and it will be replaced with the path to the folder containing the `params.json` file, so that you do not have to change the params file for every single dataset.
 - You can add comments in C style (using `//` for single line comment and `/* */` for multi line comment). This is not in the JSON language by default, but can sometimes be useful.

## The `recording` section

This section is here so that Lussac can correctly read the electrophysiological data (sampling rate, numbers of channels etc...). It has multiple required keys:

 - `file`: the path to the file containing the data in binary format (see `.dat` below).
 - `sampling_rate`: the sampling frequency of the recording (in Hz).
 - `dtype`: the number type used in the binary file.
 - `n_channels`: number of channels in the recording.
 - `uvolt`: (multiplicative) factor to convert the data to µV.
 - `prb`: the path to the prb file (to get the probe geometry). In the next version, we plan to use [ProbeInterface](https://github.com/SpikeInterface/probeinterface).

Here is an example:
```json
"recording": {
	"file": "$PARAMS_FOLDER/recording.dat",
	"sampling_rate": 30000,
	"dtype": "int16",
	"n_channels": 64,
	"uvolt": 0.195,
	"prb": "$PARAMS_FOLDER/arch.prb"
}
```

### The `.dat` file format
This is a binary format containing samples in [little-endian](https://en.wikipedia.org/wiki/Endianness) format (meaning t1 ch1  . t1 ch2 . t1 ch3 ... t1 chn . t2 ch1 ...).

### The `.prb` file format
The `.prb` file format is explained in the Spyking Circus documentation [here](https://spyking-circus.readthedocs.io/en/latest/code/probe.html).

## The `spike_sorting` section

This optional section can be used to launch the spike sorting algorithms automatically. It takes as keys all of the spike sorting algorithms you want to use, and its value will be a dict containing the information necessary to run the spike sorter:
 - `output_folder`: the folder in which the output (in Phy format) will be placed.
 - `runs`: a list containing all of the runs you want for this spike sorter, each run is a dictionary containing two keys: the `name` of the run and the parameter set `params` (the output will be `output_folder/name`).

For example if I want to run 3 analysis of MountainSort 3 and two analysis of Kilosort 2, it can look something like this:
```json
"spike_sorting": {
	"MountainSort3": {
		"output_folder": "$PARAMS_FOLDER/output",
		"runs": [
			{"name": "ms3_default", "params": {"clip_size": 60, "freq_min": 300, "freq_max": 6000, "freq_wid": 1000}},
			{"name": "ms3_ss", "params": {"clip_size": 40, "freq_min": 600, "freq_max": 6000, "freq_wid": 1000}},
			{"name": "ms3_cs", "params": {"clip_size": 120, "freq_min": 60, "freq_max": 1000, "freq_wid": 300}}
		]
	},
	"Kilosort2": {
		"output_folder": "$PARAMS_FOLDER/output",
		"runs": [
			{"name": "ks2_default", "params": {}},
			{"name": "ks2_low_thresh", "params": {"projection_threshold": [6, 3], "detect_threshold": 5}}
		]
	}
}
```

## The `phy_folders` section

If the spike sorting had been performed previously, this section should contain a list of all the folders containing the output files.
You can either leave this list empty and run the spike sorting algorithms through Lussac, or leave the previous section empty and feed Lussac with the outputs, or use both of them.

The format of this section is as follows:
```json
"phy_folders": [
	"path/to/folder1",
	"path/to/folder2",
	"path/to/folder3"
]
```

## The `post_processing` section

This is the core of Lussac, which determines how the post-processing and/or merging of multiple outputs is performed. This will run on all analyses contained in the `phy_folders` list (if you ran the spike sorters with Lussac, then their output is automatically appended to this list). There are 3 keys:

 - `tmp_folder`: Path to the folder used for temporary files (e.g. waveform extraction); the folder is created if it does not exist, and is deleted at the end. We recommend setting the tmp folder to a fast ssd (ideally an NVMe), otherwise Lussac can be very slow.
 - `logs_folder`: Path to the folder used for plots and logs files; used mainly for debugging.
 - `pipeline`: This specifies the post-processing steps that Lussac should perform and takes the form of a sequence containing multiple modules (the keys), each with a specific set of parameters (the values).

You may want to use a module only for a subset of clusters, or use different parameters for different types of clusters (e.g. in the cerebellar cortex, it's usually a good idea to separate complex spikes from non-complex spikes). Categorizing clusters is one of the pipeline's module, usually the first.

### The `units_categorization` module
This module will categorize the clusters into a group based on if it fits certain rules.
For example, the following code will take all of the clusters with a mean firing frequency between 0.5 et 2.5 Hz and categorize them as `"CS"`:
```json
"units_categorization": {
	"CS": {
		"frequency": [0.5, 2.5]
	}
}
```

You can also add multiple rules. Let's make the same rule as before, but adding the fact that we only want to categorize the cluster as a "CS" if its estimated contamination is less than 40% (note that in this particular case, due to correlations between complex spikes, the contamination estimates are artefactually increased):
```json
"units_categorization": {
	"CS": {
		"frequency": [0.5, 2.5],
		"contamination": {
			"refractory_period": [0.5, 25.0],
			"max": 0.4
		}
	}
}
```

Here is a list of all possible parameters for categorizing:
 - `frequency`: The cluster must have a mean firing frequency (in Hz) between the 2 bounds (both inclusive). The value is a list of size 2 `"frequency": [min, max]`.
 - `contamination`: The cluster must have a maximum/minimum contamination, calculated on a given refractory period. The value is a dict containing:
	 - The refractory period as a list of size 2 (in ms): `"refractory_period": [censored_period, refractory_period]`
	 - The maximal contamination allowed (inclusive): `"max": max` (optional argument)
	 - The minimal contamination allowed (inclusive): `"min": min` (optional argument)
 - `suppression_period`: The cluster must have a maximum/minimum refractory period (estimated using the auto-correlogram). The `contamination` key must have been used (with the minimum refractory period) or else this will crash. The value is a dict containing:
	 - The maximal suppression period allowed (inclusive): `"max": max` (optional argument)
	 - The minimal suppression period allowed (inclusive): `"min": min` (optional argument)
 - `ISI`: The sum of the ISI over a range must be at least/most a certain value. The value is a dict containing:
	 - The bin size of the ISI histogram (in ms): `"bin_size": 1.0` (1.0 by default)
	 - The range over which to compute the sum (in ms): `"range": [min, max]`.
	 - The maximum of the sum (inclusive): `"max": max` (optional argument)
	 - The minimum of the sum (inclusive): `"min": min` (optional argument)
 - `duplicate`: Whether the cluster is allowed to be in multiple categories? For exemple `"duplicate": {"CS": false}` means that even though the cluster satisfies all of the other criteria, if it is already categorized in the "CS" category then it cannot be in this category.

### The `units_recategorization` module
This works in the same way as the previous module `units_categorization`, except that it doesn't go through all of the clusters. If you recategorize "CS", then it will only check the clusters that were previously labelled as "CS" to check if they pass the new rules.

### The `remove_bad_units` module
This module will remove the clusters that meet one the given criteria.
For example, the following code will remove all clusters labelled "CS" if their mean amplitude (calculated from 5000 spikes with a window of [-1.0, 3.0] ms on the 3 best channels, filtered with a 2nd order butterworth bandpass-filter at 60-6000 Hz) isn't at least 30 µV. Also, it will remove any cluster not in any category if they have a mean firing frequency of less than 1 Hz or if their contamination is more than 30%.
```json
"remove_bad_units": {
	"CS": {
		"amplitude": {
			"filter": [2, 60, 6000],
			"min": 30,
			"waveforms": {
				"ms_before": 1.0,
				"ms_after": 3.0,
				"max_spikes_per_unit": 5000,
				"max_channels_per_waveforms": 3
			}
		}
	},
	"rest": {
		"frequency": {
			"min": 1.0
		},
		"contamination": {
			"refractory_period": [0.3, 1.0],
			"max": 0.3
		}
	}
}
```
Note that the keyword `"rest"` here was used instead of a category name to say that we want to do this on all cluster not in any category. The keyword `"all"` would be used to do it on all clusters, regardless of their category (see Miscellaneous at the end).

Here is a list of all possible parameters for removing clusters:
- `all`: Will delete all of the given clusters. You can give any value `"all": {}`.
- `frequency`: The cluster must have a minimum/maximum mean firing frequency, or else it is deleted. The value is a dict containing:
	- The minimal frequency (in Hz, inclusive): `"min": min` (optional argument)
	- The maximal frequency (in Hz, inclusive): `"max": max` (optional argument)
- `contamination`: The cluster must have a maximum/minimum contamination (calculated on a given refractory period) or else it is deleted. The value is a dict containing:
	 - The refractory period as a list of size 2 (in ms): `"refractory_period": [censored_period, refractory_period]`
	 - The maximal contamination allowed (inclusive): `"max": max` (optional argument)
	 - The minimal contamination allowed (inclusive): `"min": min` (optional argument)
 - `amplitude`: The cluster must have a minimum/maximum amplitude on its best channel, or else it is deleted. The value is a dict containing:
	 - The information for waveform extraction (see [SpikeInterface `get_unit_waveforms()`](https://github.com/SpikeInterface/spiketoolkit/blob/master/spiketoolkit/postprocessing/postprocessing_tools.py#L20)) : `"waveforms": {...}`
	 - The information for waveform filtering: `"filter": [order, min_f, max_f]` (optional argument)
	 - The minimal amplitude allowed (in µV, inclusive): `"min": min` (optional argument)
	 - The maximal amplitude allowed (in µV, inclusive): `"max": max` (optional argument)
 - TODO: add parameter to enable/disable plotting

### The `center_waveform` module
This module aligns waveforms within the clusters (this can be necessary because spikes can be detected with some jitter, which can really harm the mean waveform). It has only tested for the cerebellar Purkinje cell complex spikes. Using this module on non-complex spikes will probably take a lot of time for very little gain. Outside of this tested scenario, use at your own risk! (We would actually love some feedback).
Here is an example for center the waveforms of a complex-spike cluster:
```json
"center_waveform": {
	"CS": {
		"filter": [2, 300, 4000],
		"n_process": 8,
		"max_change": [2, 1.5],
		"ref_window": [1.5, 3],
		"ref_samples": 150,
		"ref_max_shift": 30
	}
}
```

If you want a detailed explanation on how this module works, please read the corresponding paper.
Here is a list of all possible parameters for centering the waveforms:
 - `filter`: To correctly filter the individual waveforms. The value is a list of size 3 `"filter": [order, min_f, max_f]`.
 - `max_change`: The maximum time shift allowed (in ms). The value is a list of size 2 `max_change: [max_shift_before, max_shift_after]`.
 - `ref_window`: The duration of the reference waveform (in ms). The value is a list of size 2 `ref_window: [ms_before, ms_after]`.
 - `ref_samples`: How many samples should be chosen randomly to construct the reference waveform. The value is a positive integer.
 - `ref_max_shift`: When making the reference, if a waveform was shifted by more time points than this value, it is not considered when taking the median of all waveforms. The value is a positive integer.
 - `waveforms`: Information about how to extract the waveforms. The value is a dict with the same parameters as [SpikeInterface `get_unit_waveforms()`] (`ms_before`, `ms_after` and `max_spikes_per_unit` are set automatically).
 - `n_process`: The number of process used on the CPU (to accelerate the computation). Will depend on your computer's capacities. Leave at one for single-threading.

### The `center_cluster` module
This module will find the highest peak and center the cluster's mean waveform to it (i.e. place the peak at t=0). On top of having nice means centered at 0, this module is useful for other modules when comparing clusters.
Here is an example of what it can look like for standard spikes:
```json
"center_cluster": {
	"all": {
		"waveforms": {
			"ms_before": 1.5,
			"ms_after": 1.5,
			"max_spikes_per_unit": 10000,
			"max_channels_per_waveforms": 5
		},
		"filter": [2, 300, 9000]
	}
}
```

Here is a list of all possible parameters for centering the clusters:
 - `waveforms`: Information about how to extract the waveforms. The value is a dict with the same parameters as [SpikeInterface `get_unit_waveforms()`](https://github.com/SpikeInterface/spiketoolkit/blob/master/spiketoolkit/postprocessing/postprocessing_tools.py#L20)).
 - `filter`: Filters the mean waveforms. The value is a list of size 3 `"filter": [order, min_f, max_f]`.
 - `threshold_std`: Will take the first peak that crosses a threshold equals to this value times the standard deviation of the mean waveform. The value is a positive number greater than 1. ## sd on how many channels.
 - TODO: Add more parameters (e.g. highest peak, first one etc...).

### The `remove_duplicates` module
This module will remove any duplicated spike in the clusters, which can arise from some spike-sorting algorithms, or within Lussac (e.g. when merging clusters). We highly recommend using this module after the `merge_clusters` module as it does not necessarily delete duplicated spikes that may arise from merging. However, the `merge_sortings` module does it by default (as it is more critical).

When a duplicate (2 spikes less than $x$ ms apart) is found, the least similar spike to the mean waveform is removed.
Here is an example of what it can look like for standard spikes:
```json
"remove_duplicates": {
	"all": {
		"window": 0.2,
		"filter": [2, 300, 6000],
		"waveforms": {
			"ms_before": 1.0,
			"ms_after": 1.0,
			"max_channels_per_waveforms": 5
		}
}
```

Here is a list of all possible parameters for removing duplicated spikes:
 - `window`: Time between two spikes to be considered a duplicate (in ms, inclusive). The value is a positive number.
 - `waveforms`: Information about how to extract the waveforms. The value is a dict with the same parameters as [SpikeInterface `get_unit_waveforms()`](https://github.com/SpikeInterface/spiketoolkit/blob/master/spiketoolkit/postprocessing/postprocessing_tools.py#L20)).

### The `merge_clusters` module
This modules identifies clusters that come from the same unit (based on correlogram and waveform comparisons), and merges them if it increases the cluster's score (see corresponding paper for more details).
Here is an example configuration:
```json
"merge_clusters": {
	"spikes": {
		"refractory_period": [0.3, 1.0],
		"max_reshift": 0.5,
		"correlogram_check": {
			"max_time": 50.0,
			"bin_size": 1.0/3.0,
			"filter": [2, 800],
			"similarity": 0.7,
			"window": {
				"type": "adaptative",
				"limit": 25.0,
				"filter": [2, 300],
				"threshold_mean": 0.5
			}
		},
		"waveform_validation": {
			"similarity": 0.7,
			"filter": [2, 300, 6000],
			"ms_before": 1.5,
			"ms_after": 1.5,
			"max_spikes_per_unit": 10000,
			"max_channels_per_waveforms": 5,
			"n_process": 1
		},
		"score_validation": {
			"good_noise_ratio": 1.5,
			"duplicates_window": 0.3
		},
		"plot_similarity": false
	}
}
```

Here is a list of all possible parameters of merging clusters:
 - `refractory_period`: The cluster's refractory period. The value is a list of size 2 `"refractory_period": [censored_period, refractory_period]`.
 - `max_reshift`: Maximum reshifting allowed when comparing two clusters (in ms). The value is a positive number.
 - `correlogram_check`: A dict containing all the parameters for comparing the correlograms:
	 - `max_time`: The correlogram is computed on $\pm$max_time (in ms). The value is a positive number.
	 - `bin_size`: Correlogram bin size (in ms). The value is a positive number.
	 - `filter`: Lowpass filter for the correlogram (to reduce noise). The value is a list of size 2 `"filter": [order, max_f]`. TODO: Include min_f as None for uniformity?
	 - `similarity`: The minimum similarity to consider the 2 cluster to be similar in terms of correlograms. The value is a number between 0 and 1.
	 - `window`: A dict containing the parameters controlling the type of window in which the correlogram difference will be computed:
		 - `type`: How is the window determined? Is it a fixed window (`"fix"`) or is it to be determined by Lussac (`"adaptative"`).
		 - `limit`: The fixed window value (in ms) or the maximum limit for an adaptive window. The value is a positive number.
		 - `filter`: How the correlogram is filtered to determined the window (in the adaptive window only). The value is a list of size 2 `"filter": [order, max_f]`.
		 - `threshold_mean`: The adaptive window takes the first minimum of the second derivative that is above threshold_mean * mean of the correlogram.
 - `waveform_validation`: A dict containing all the parameters for comparing the waveforms:
	 - `filter`: Filter for the mean waveforms. The value is a list of size 3 `"filter": [order, min_f, max_f]`.
	 - `n_process`: The number of CPU processes used for filtering the waveforms. The value is a non-null positive integer.
	 - `waveforms`: Information about how to extract the waveforms. The value is a dict with the same parameters as [SpikeInterface `get_unit_waveforms()`]
	 - `similarity`: The minimum similarity to consider the mean waveforms to be similar. The value is a number between 0 and 1.
 - `score_validation`: A dict containing all the parameters for checking the increase in score:
	 - `good_noise_ratio`: Corresponds to $k$ in the score formula. The value is a positive number greater than 1.
	 - `duplicates_window`: Window (in ms) under consecutive spikes are considered duplicated. The value is a positive number. TODO: should just take `censored_period`? TODO: should move `refractory_period` here?
 - `plot_similarity`: If true, will provide a scatter plot showing the correlogram similarity (x axis) and waveform similarity (y axis) computed for each pair.

### The `export_sortings` module
This module allows to export all the sortings in their current state. This is useful for debugging, if you wish to examine your sortings look like at a certain step of the pipeline.
The module works exactly like the `export` module (see below).

Here is an example of what it might look like:
```json
"export_sortings": {
	"path": "$PARAMS_FOLDER/lussac/intermediate_outputs",
	"export_params": {

	},
	"refractory_period": {
		"CS": [1.0, 30.0],
		"SS": [0.4, 2.0],
		"MS": [0.3, 0.9]
	}
}
```

### The `merge_sortings` module
This module merges all the sortings into one. This module is very close to `merge_clusters`, for more details, please see the corresponding paper.

Here is a list of all possible parameters of merging sortings:
 - `refractory_period`: The cluster's refractory period. The value is a list of size 2 `"refractory_period": [censored_period, refractory_period]`.
 - `max_reshift`: Maximum reshifting allowed when comparing two clusters (in ms). The value is a positive number.
 - `duplicated_spike`: TODO: shouldn't this be the same as the censored_period?
 - `similarity_validation`:  A dict containing all the parameters for comparing coincident spikes:
	 - `window`: Time (in ms) under which 2 spikes are considered to be coincident. The value is a positive number.
	 - `min_similarity`: Minimum proportion of spikes that need to be coincident for two clusters to be considered potentially from the same unit. The value is a number between 0 and 1.
	 - `n_process`: The number of process used on the CPU (to accelerate the computation). Will depend on your computer's capacities. Leave at one for single-threading. 
 - `correlogram_check`: Same as that in `merge_clusters`
 - `waveform_validation`: Same as that in `merge_clusters`.
 - TODO: Make more parameters.

### The `export` module
This module performs the final export, after having merged all of the sortings into one. There are 3 keys:
 - `path`: The path to the folder where the final output will be exported. TODO: check if it creates the folder and parent folder if they do not exist.
 - `export_params`: A dict containing the parameters for the [SpikeInterface export_to_phy](https://github.com/SpikeInterface/spiketoolkit/blob/master/spiketoolkit/postprocessing/postprocessing_tools.py#L1243) function. For a faster export, we recommend setting `compute_pc_features` and `compute_amplitudes` to `False` (but due to a bug in the *Legacy* version, this will render a worse mean in the export).
 - `refractory_period`: A dict containing the refractory period of all the categories (to export the estimated contamination). If a cluster is not in any category, it will be exported with category `"MS"` which stands for Miscellaneous Spike.
 - TODO: add parameter `"fast"` to have a fast export with a noisy mean, or slow export (espacially on hdd) with everything.

Here is an example configuration:
```json
"export": {
	"path": "$PARAMS_FOLDER/lussac/final_output",
	"export_params": {

	},
	"refractory_period": {
		"CS": [1.0, 30.0],
		"SS": [0.4, 2.0],
		"MS": [0.3, 0.9]
	}
}
```

### Miscellaneous
When specifying the category for a module, you can instead specify `"all"` to apply the module to all clusters regardless of their classification. You can also specify `"rest"` to apply the module to all clusters not categorized in any category.

One problem with `dict` is that they cannot have two keys with the same name. Thus, in order to have the ability to run modules multiple times at different steps in the pipeline, you can add `_X` (where `X` is a digit or a series of digits) to any module name ; it will work just the same as without this suffix.

Also, if you want to run a module only on a subset of sortings (rather than all of them), you can add as a parameter the key `"sortings"`, containing a list with the indices of the sortings for which the module will apply.
For example:
```json
"remove_bad_units" { // Sortings 0, 4 and 9 are not suited for high-frequency clusters.
	"spikes": {
		"sortings": [0, 4, 9],
		"frequency": {
			"max": 10.0
		}
	}
}
```