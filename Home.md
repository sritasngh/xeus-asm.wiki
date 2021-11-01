Welcome to the xeus-asm wiki!

### Steps to run the project:
* Clone this repository.

* Download miniconda [link](https://conda.io/projects/conda/en/latest/user-guide/install/linux.html#installing-on-linux)

* create a virual env 
``` bash
   $ conda create -n vasm
```
* Activate virtual environment that you created

```bash
  $ conda activate vasm
```
* Install dependencies

```bash
  $ conda install -c conda-forge jupyter xeus xtl nlohmann_json cppzmq
```
* Make a build directory to store all the build files
 
```bash
  $ mkdir build
```
* Change directory to build folder

```bash
  $ cd build
```

* Configure CMake

```bash
  $ cmake .. -DCMAKE_INSTALL_PREFIX=$CONDA_PREFIX
```

* Build the project by

```bash
  $ make
```

* Install application

```bash
  $ make install
```

* Launch Jupyter Notebook in the browser

```bash
  $ jupyter notebook
```

* Launch Jupyter Notebook in the terminal

```bash
  $ jupyter console --kernel=xasm
```

* Enter your code: enter your assembly code.

* To terminate the code, enter `HLT` command.

* To clean build folder

```bash
  $ sudo rm -rf *
```
* Remove the virtual environment you create

```bash
  $ conda env remove -n vasm
```

