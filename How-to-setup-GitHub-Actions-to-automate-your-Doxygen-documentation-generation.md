This tutorial assumes you have completed the previous tutorial, [How to set up Doxygen for your Unity project from scratch](https://github.com/RCL-Studio-X/Doxygen-Unity-Template/wiki/How-to-Set-Up-Doxygen-with-Unity-from-Scratch). Please make sure you have finished that tutorial first before starting this one.

### Step 1: Set up your Doxyfile.

Make sure this is set as your `INPUT_FILTER` in your `Doxyfile`.
```
INPUT_FILTER           = bash tooltip_filter.sh
```

### Step 2: Ensure that `tooltip_filter.sh` is in your project folder.

- [Download the script](https://github.com/RCL-Studio-X/Doxygen-Unity-Template/blob/main/tooltip_filter.sh) and place it in your project folder.
- Commit this file to your main branch on Github.

### Step 3: Create a Github Actions Workflow.

1. Create a folder called `.github` in your project folder.
2. Create a folder in `.github` called `workflows`.
3. In the `workflows` folder, add a file called `doxygen.yml` and paste the text below into it, or [download it from this repository](https://github.com/RCL-Studio-X/Doxygen-Unity-Template/blob/main/.github/workflows/doxygen.yml). Commit this file to the main branch on your GitHub repository.
```yml
name: Generate Doxygen Documentation

on:
  push:
    branches:
      - main

permissions:
  contents: write
  pages: write
  id-token: write

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: chmod tooltip_filter.sh
        run: chmod +x tooltip_filter.sh

      - name: Install Doxygen
        run: |
          sudo apt-get update
          sudo apt-get install -y doxygen graphviz

      - name: Build Documentation
        run: doxygen Doxyfile

      - name: Upload documentation artifact (docs folder)
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./docs

  deploy:
    needs: build
    runs-on: ubuntu-latest

    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}

    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

### Step 4: Set up Github Actions in your repository's settings.

1. Go to your repository on the github website:
2. Settings → Pages → Source → GitHub Actions
This tells GitHub that Actions will handle deployment.
<img width="1805" height="716" alt="image" src="https://github.com/user-attachments/assets/d2bae324-17b9-4e10-b491-35dd3beef31e" />

