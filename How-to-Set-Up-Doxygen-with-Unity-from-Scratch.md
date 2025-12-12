### Step 1: Set up your Unity project

This may go without saying, but create your Unity project. Connect it to a version control program such as Git or Github if you so desire.

### Step 2: Set up your Doxyfile

[Download the `Doxyfile`](https://github.com/RCL-Studio-X/Doxygen-Unity-Template/blob/main/Doxyfile) from the template repository.
- Place it in the directory where your Unity project is located (The folder containing the folders `Assets`, `Packages`, and `ProjectSettings` in it).

Now, open the `Doxyfile` with a text editor such as Notepad or Visual Studio Code.

Parameters to edit in the `Doxyfile`:
- `PROJECT_NAME`: set this to the name of your project.
- `PROJECT_BRIEF`: set this to a short description of your project.
- `PROJECT_LOGO` and `PROJECT_ICON`: set these to the filenames of PNG images placed in the root of your project folder (The folder containing the folders `Assets`, `Packages`, and `ProjectSettings` in it). Make sure to follow the width and height rules as outlined in the comments in the Doxyfile.
- `OUTPUT_DIRECTORY`: set this to `docs` (For those using Git version control, add `docs` to your `.gitignore`).
- `INPUT`: set to `Assets/_Scripts` or wherever your scripts folder is located. The Doxyfile is setup such that it will recursively search this folder.

### Step 3: Tooltip to XML documentation conversion

In Unity, you can add "Tooltips" to public variables so when you hover over them in the inspector window, you can see a short description of the variable. 

Here is an example:
```csharp
[Tooltip("Auto-advance to the next video after the current one finishes.")]
public bool autoAdvanceVideo = false;
```
Unfortunately, these are not converted to [XML documentation](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/xmldoc/recommended-tags) by Doxygen automatically, and we're going to have to add in custom functionality to Doxygen to convert these to XML comments.

To do this, we can assign a script to the `INPUT_FILTER` parameter in the `Doxyfile`. This repository provides two scripts, one written in python ([tooltip_filter.py](https://github.com/RCL-Studio-X/Doxygen-Unity-Template/blob/main/tooltip_filter.py)) and one written in bash ([tooltip_filter.sh](https://github.com/RCL-Studio-X/Doxygen-Unity-Template/blob/main/tooltip_filter.sh)). 

**To use Python for Tooltip conversion on your own computer:**
- You must have [python](https://www.python.org/downloads/) installed on your machine, and [the executable `python.exe` or `python3.exe` must be on your PATH](https://realpython.com/add-python-to-path/).
- [Download the python script](https://github.com/RCL-Studio-X/Doxygen-Unity-Template/blob/main/tooltip_filter.py) and place it in your Unity project directory.
- Then set this as your `INPUT_FILTER` in your `Doxyfile`: `python tooltip_filter.py` OR `python3 tooltip_filter.py` depending on what your python executable is named.

**To use bash for Tooltip conversion on your own computer:**
- You must have bash installed on your machine.
- [Download the bash script](https://github.com/RCL-Studio-X/Doxygen-Unity-Template/blob/main/tooltip_filter.sh) and place it in your Unity project directory.
- Give the script proper permissions by running this command in a terminal: `chmod +x tooltip_filter.sh`
- Then set this as your `INPUT_FILTER` in your `Doxyfile`: `bash tooltip_filter.sh`

### Step 4: Generate the documentation with Doxygen on your own computer

This step is not needed if you are planning on [generating documentation with Github Actions](https://github.com/RCL-Studio-X/Doxygen-Unity-Template/wiki/How-to-setup-GitHub-Actions-to-automate-your-Doxygen-documentation-generation).

1. [Download Doxygen](https://www.doxygen.nl/download.html).
2. Ensure Doxygen is in your PATH ([How to do add to PATH on Windows](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/) | [How to add to PATH on Linux](https://phoenixnap.com/kb/linux-add-to-path)).
3. Open a command line terminal and navigate to your project directory.
4. Run the command: `doxygen Doxyfile`

Now you should be able to go into the `docs` folder and double click `index.html`, and you should be able to navigate the generated documentation HTML.