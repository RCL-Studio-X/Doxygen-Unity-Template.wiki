### Step 1: Set up your Unity project

This may go without saying, but create your Unity projecct. Connect it to a version control program such as Git or Github if you so desire.


### Step 2: Set up your Doxyfile

Download the Doxyfile from the template repository with this link: (LINK NEEDED)
- Place it in the directory where your Unity project is located (The folder containing the folders `Assets`, `Packages`, and `ProjectSettings` in it).

Now, open the Doxyfile with a text editor such as Notepad or Visual Studio Code.

Parameters to edit in the Doxyfile:
- `PROJECT_NAME`: set this to the name of your project.
- `PROJECT_BRIEF`: set this to a short description of your project.
- `PROJECT_LOGO` and `PROJECT_ICON`: set these to the filenames of PNG images placed in the root of your project folder (The folder containing the folders `Assets`, `Packages`, and `ProjectSettings` in it). Make sure to follow the width and height rules as outlined in the Doxyfile.
- `OUTPUT_DIRECTORY`: set this to `docs`. (For those using version control, add `docs` to your `.gitignore`.
- `INPUT`: set to `Assets/_Scripts` or wherever your scripts folder is located.
- `INPUT_FILTER` (FOR LATER)

### Step 3: Tooltip to XML documentation conversion

In Unity, you can add "Tooltips" to public variables so when you hover over them in the inspector window, you can see a short description of the variable. 

Here is an example:
```csharp
[Tooltip("Auto-advance to the next video after the current one finishes.")]
public bool autoAdvanceVideo = false;
```
Unfortunately, these are not converted to [XML documentation](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/xmldoc/recommended-tags) by Doxygen, and we're going to have to add in custom functionality to Doxygen to convert these to XML comments. 
