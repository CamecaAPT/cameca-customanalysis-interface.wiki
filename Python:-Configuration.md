# Python Configuration

After installing the Python extension, but before running analysis, open up the Configuration menu in AP Suite. Under *Options* (not *Extensions*), find the matching entry for the extension under *Extension Options*. This name can be configured by the extension developer, but defaults to the "Extension Name - Python Options". Contact the extension developer for instructions if no matching entry is in the list.

Python Options:

<img src="https://github.com/user-attachments/assets/5d2ab92d-ce48-4bd8-9013-10fc7aecbe58" width=50% height=50%>

The buttons are actions that will attempt to automatically guide a user through configuring the extension to link to the Python installation on their machine.

## Quick Guide
It is expected that the user has Python installed on the computer before following these steps. In most cases, a user will only have a single instance of the standard Python installation available. In this basic case, it should only be necessary to.

1. Click *Try Auto-Detect Python* and the DLL and EXE paths will be populated, and other options will be changed as necessary if a non-standard distribution of Python was found (such as Anaconda or Miniconda).
2. The Create Virtual Environment dialog window will automatically be displayed. Click *Create* and wait for the virtual environment to be created. Click *Ok* when finished.
3. Click *Apply Changes*

In most cases, this should be sufficient configuration, and you may begin use of the Python extension. For more details on the configuration process, see below.

***

⚠️ The default virtual environment location is inside the extension installation directory. This means that when a Python extension is updated, the virtual environment will be deleted. This is intentional to be safe, as updates to the extension may include changes to the requirements.txt file listing 3rd party dependencies or versions which may no longer be compatible. With no way to reliably check this, it is safer to have users recreate the virtual environment after updating the extension.

**After each extension update, open the options, click "Try Auto-Create Virtual Environment", and run "Create" again.**

***


## Python Configuration Details
### Try Auto-Detect Python
Start by clicking *Try Auto-Detect Python*. This will attempt to locate one or more existing installation of Python on your computer. When a selection is made, it will populate the relevant options and display the next step if necessary.

Depending on how many instances of Python are found on the computer, the following actions can happen which triggering this action.
 
* [0] If no Python installation is found, a prompt will be displayed with a link to the website to download Python. Download the appropriate version as necessary for the extension, install it, then click *Try Auto-Detect Python* again.

  <img src="https://github.com/user-attachments/assets/9a81e9af-ef0f-400c-841a-43ebb8380bfb" width=50% height=50%>
* [1] In the most common scenario of a single installation being found, that installation will immediately be selected for use and the relevant options will be populated.
* [2+] If multiple installations are found, a dialog window will display, prompting the user to select the desired installation to use. After selecting, the relevant options will be populated.

  <img src="https://github.com/user-attachments/assets/3db246f3-54ed-485c-8f30-b786bac5be04" width=50% height=50%>

After a selection is applied, the *Python DLL Path* and *Python EXE Path* options will always be set using the paths from the detected and selected Python installation.

Then, the *Try Auto-Configure Python Option* will automatically be run. See below for details on this action.

Finally, a check will be made to determine if the expected Python virtual environment (venv) exists. If not, the dialog window from the *Try Auto-Create Virtual Environment* feature will be displayed. See below for details.

### Auto-Create Virtual Environment

Each extension requires a virtual environment to be created. This is simply a folder located somewhere on the computer where 3rd party dependencies of the Python extension can be installed. This is always required, as the core Python support for AP Suite itself requires at least one package that doesn't come included with Python. The folder for each extension ensures that extensions of different versions can still be installed and used at the same time, despite potentially not using the same version of the same 3rd party dependencies.

The default path for this virtual environment is a folder that is created in the installed extension directory called "venv". The dialog window display here automates the process of managing this folder for the end user without having to leave the application.

<img src="https://github.com/user-attachments/assets/de989b12-f932-44a4-b26a-5a7926d2a59b" width=50% height=50%>

This tool simply runs a number of text commands for the user with a single button click. These commands are generated from the configured exe path, extension directory, and the identification of a "requirements.txt" file in the extension package provided by the developer to list the required dependencies. The commands are show on the top of the window. If desired, a user can always copy these commands and manually run them in a Command Prompt or PowerShell terminal, especially if there are any small changes that have to be made on specific machines to handle uncommon edge case problems.

Click *Create* to execute the commands and create the "venv" folder. The results of the command will be displayed in the text box at the bottom of the window. When completed, there will be text indicating that the virtual environment was created successfully.

<img src="https://github.com/user-attachments/assets/ee8b2f45-b5aa-4c22-9f17-44e1b596c44c" width=50% height=50%>

Click *Ok* to close the window and return to options.

### Try Auto-Configuration Python Options
Different Python distributions can require different internal application setup to correctly link the Python interpreter to the AP Suite application. A set of options that work for a standard CPython installation (from python.org) is set as default. An alternate set of options that works to support Anaconda or Miniconda distributions has been experimentally identified.

Clicking this button simply attempts to identify if the selected paths refer to a Python or Anaconda distribution, then sets the next four options to one of two included presets based on this attempted identification.

This function is automatically called as part of the Auto-Detect functionality in the first step, so it is usually unnecessary to manually run this again. The options can all be independently changed as well if necessary to get the extension working on the user computer.

|   |   |
|---|---|
| Additional PATH Environment Variable Paths | Python relies on several environment variables so all components of the program are aware of where to find other components. In general, the necessary values should be set on the special PATH environment variable. But Anaconda appears to require setting some additional paths to sub-folders of the Anaconda distribution installation. This option allows adding a list of semicolon separated paths to be included in the PATH environment variable when the Python interpreter is launched. |
| Apply Anaconda Fix | Sets KMP_DUPLICATE_LIB_OK=True. Necessary for Anaconda to function correctly with AP Suite due to both Anaconda and AP Suite including independent links to the Intel Math Kernel Library. Enable when using Anaconda Python distributions, otherwise it likely should be disabled. |
| Set NoSiteFlag | Set the NoSiteFlag to disable loading the site module. Must be called before Initialize. [https://docs.python.org/3/c-api/init.html#c.Py_NoSiteFlag](https://docs.python.org/3/c-api/init.html#c.Py_NoSiteFlag). This can be necessary for standard distributions to avoid loading files that lock in some configuration before the Python code itself can run its own self-configuration. Needed and included by default for standard Python installations, but causes problems with Anaconda setup. |
| PYTHONHOME Environment Variable | An additional environment variable that points to standard Python libraries. Can be necessary to set this to Anaconda specific paths for Anaconda distributions, but otherwise can generally be left blank. |