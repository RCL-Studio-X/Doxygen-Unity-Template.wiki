This tutorial assumes you have completed the previous tutorial, [How to set up Doxygen for your Unity project from scratch](https://github.com/RCL-Studio-X/Doxygen-Unity-Template/wiki/How-to-Set-Up-Doxygen-with-Unity-from-Scratch). Please make sure you have finished that tutorial first before starting this one.

**DISCLAIMER:** _**This tutorial will only work if your project is public or if you have a paid Github account.**_

### Step 1: Set up your Doxyfile.

Make sure this is set as your `INPUT_FILTER` in your `Doxyfile`.
```
INPUT_FILTER           = bash tooltip_filter.sh
```

### Step 2: Ensure that `tooltip_filter.sh` is in your project folder.

- [Download the script](https://github.com/RCL-Studio-X/Doxygen-Unity-Template/blob/main/tooltip_filter.sh) and place it in your project folder.
- Commit this file to your main branch on Github.

### Step 3: Set up Github Actions in your repository's settings.

1. Go to your repository on the Github website:
2. Settings → Pages → Source → Change to `GitHub Actions`

This tells GitHub that Actions will handle deployment of your repository's website.

### Step 4: Create a Github Actions Workflow.

1. Create a folder called `.github` in your project folder.
2. Create a folder in `.github` called `workflows`.
3. [Download `doxygen.yml`](https://github.com/RCL-Studio-X/Doxygen-Unity-Template/blob/main/.github/workflows/doxygen.yml) from this repository, and place it in the `workflows` folder.
4. Commit and push this to your main branch, and your website should now be live. You can check for the website link in the Pages section of your repository's settings.

Now every time you push to the main branch, your C# documentation will automatically be generated and published to your repository's website.