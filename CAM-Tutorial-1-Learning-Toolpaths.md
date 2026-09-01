# CAM Tutorial 1: Learning Toolpaths

## Overview

This tutorial walks you through CAM programming in Fusion 360. The goal is to get comfortable with Fusion and the general workflow of taking a part from CAD to toolpaths.

### What will you be programming?

Meet Smiley. He is designed to walk you through the main toolpaths we use in robotics.

![Smiley part](images/smiley-part.png)

### What are the toolpaths?

Starting with Smiley's eyes, the main toolpaths we use are:

- Bore
- 2D Adaptive Clearing
- 2D Pocket

By the end of this exercise you will have used all three and have a better understanding of how Fusion 360 works.

## Where to start: exporting from Onshape

Before we can get into toolpaths, we need to export the CAD design (the part we are going to machine) from Onshape and import it into Fusion 360.

1. Open Onshape and log in to the team account.
2. Click **Team 2393**.
3. Double-click the **Offseason projects** folder.

![Onshape team home](images/onshape-team-home.png)

4. Double-click the **CAM training** folder.

![Offseason projects folder](images/onshape-offseason-folder.png)

5. Double-click the **Learning toolpaths** project.

![CAM training folder](images/onshape-cam-training-folder.png)

6. Once it opens, right-click the model and choose **Export**.

![Export from the right-click menu](images/onshape-export-menu.png)

7. Rename the file to something that makes sense, set the format to **STEP**, and click **Export**.

![Export dialog with STEP selected](images/onshape-export-dialog.png)

The file will land in your Downloads folder.

## Working in Fusion 360

### Create a hybrid design

1. Open Fusion 360 and make sure you are in **My Fusion**.
2. Click the blue **New Design** button.

![Fusion home screen](images/fusion-home-new-design.png)

3. Choose **Hybrid Design**, then **Create New**.

![Hybrid Design option](images/fusion-hybrid-design.png)

### Upload the STEP file

If the Data Panel sidebar (the one showing "2026 parts" etc.) is not visible, click the Data Panel icon. You may need to click into one of the year folders to reach the icon.

1. Click **Open on the Web**.

![Data panel with Open on the Web](images/fusion-data-panel.png)

2. Log in to your account.
3. Make sure you are in **2393 2026** and on the **Content** tab.
4. Double-click the **Offseason** folder.

![Fusion web projects](images/fusion-web-projects.png)

5. Confirm you are in the right place, then double-click **CAM training**.

![Offseason folder on the web](images/fusion-web-offseason.png)

6. Create a folder named after yourself. This is where all your training programs go.
7. Open your folder and click **Upload > File**.

![CAM training folder on the web](images/fusion-web-cam-training.png)

8. Go to your Downloads folder and upload the STEP file.

![STEP file selected](images/step-file-name.png)

### Open the file in Fusion

Back in the Fusion app:

1. Make sure you are in **Projects**.
2. Click into **CAM training**.
3. Click into your named folder and find the file you uploaded.
4. Double-click your **smiley** file.

![Opening the smiley file](images/fusion-open-smiley.png)

5. Click **Design**, then **Manufacture**.

This switches from the CAD side of Fusion to the machining side.

![Switching to the Manufacture workspace](images/fusion-manufacture-workspace.png)

## How to navigate CAM

Moving around in Fusion is different from Onshape. Basic mouse controls:

| Action | Control |
|---|---|
| Rotate | Hold **Shift** + middle mouse button, move mouse |
| Zoom | Scroll wheel |
| Pan | Hold middle mouse button, move mouse |

### Create a setup

1. Click **Setup**. This creates a boundary (stock) around your part.

![Setup button](images/fusion-setup-button.png)

For this project we use the simpler setup because we will not actually be machining Smiley. Other projects will use a different setup.

2. Under Stock Point, choose **Box Point**.
3. Select the bottom-left corner of Smiley.
4. Click **OK**.

![Selecting the stock point](images/fusion-setup-stock-point.png)

### Bore the eyes

1. Click the **2D** dropdown.
2. Click **Bore**.

![2D dropdown with Bore](images/fusion-2d-bore.png)

> **Work in progress:** the remaining bore, adaptive clearing, and pocket steps have not been written yet.
