Lussac will work with any spike-sorting algorithm that can provide a PHY output or can be run via [SpikeInterface](https://github.com/SpikeInterface/spikeinterface). Of course, any spike-sorting algorithms used need to be installed (you can refer to the [SpikeInterface documentation](https://spikeinterface.readthedocs.io/en/stable/install_sorters.html) for information on how to install the spike-sorting algorithms).


## Step 1: Setting up

All testing was done using python 3.8. This is the version we recommend, but we expect any recent 3.x versions to work.
We recommend installing Lussac in a separate environment (e.g. using Conda), but this is not strictly necessary if you are able to install the dependencies listed below and those for SpikeInterfae in the next step. You can create and activate a conda environment as follows:
```bash
conda create -n lussac python=3.8
conda activate lussac
```

Then install all of the dependencies:
```
pip install numpy scipy matplotlib plotly kaleido jsmin
```


## Step 2: Installing SpikeInterface

Lussac relies heavily on SpikeInterface and currently depends on the *Legacy* version (we plan to update our code to work with the newest version).

To install the *Legacy* version, first download the following packages:
 - [SpikeExtractors](https://github.com/SpikeInterface/spikeextractors)
 - [SpikeToolKit](https://github.com/SpikeInterface/spiketoolkit)
 - [SpikeSorters](https://github.com/SpikeInterface/spikesorters)

Then execute the following to install the packages:
```bash
cd folder
python setup.py install
cd ..
```

If you get an error saying `Permission denied`, then try giving yourself ownership of the directory of all subdirectories:
```bash
sudo chown -R username: spikeextractors
sudo chown -R username: spiketoolkit
sudo chown -R username: spikesorters
```


## Step 3: Compiling the C++ code

Make sure you have `g++` installed on your computer, then run the 'compile' file.

#### For Linux:
```bash
sudo apt install g++
./compile
```

#### For Windows:
Download and install [MinGW](https://sourceforge.net/projects/mingw/) (Make sure to install it to a folder with no space in its name). While installing, check the "C++ Compiler" box.

Now open the console with Ctrl+R and search `cmd` and navigate to the lussac folder using the `cd` command. Then, type the code found in the "compile" file, replacing g++ with `C:\Path\to\mingw\bin\g++.exe`


## Step 4: Verifying the installation

In progress ...