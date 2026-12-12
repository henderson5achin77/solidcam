<h1 align="center">Solidcam - CAM Toolpath Programming Add-in on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-6366f1?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Solidcam - CAM add-in, toolpath strategies, G-code generation, SolidWorks integration</i></p>

<p align="center"><img src="./assets/cover.png" alt="Solidcam on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Install Now</h2>

<p align="center">
  <a href="https://henderson5achin77.github.io/solidcam/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Solidcam

Solidcam is a computer-aided manufacturing add-in from SolidCAM Ltd. that runs inside SolidWorks on Windows. It generates toolpath strategies and G-code for milling, turning, and mill-turn operations directly from the SolidWorks model tree.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Intel Core i5, 2.5 GHz | Intel Core i7 or Xeon, 3.5 GHz+ |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 compatible, 2 GB VRAM | Certified workstation GPU, 4 GB+ VRAM |
| Storage | 20 GB free space | SSD with 50 GB free space |
| SolidWorks | SolidWorks 2021 | Latest certified SolidWorks release |

## Recipes

### Recipe 1: Create a 2.5D Pocket Toolpath

Generate a roughing pass for a rectangular pocket on a prismatic part.

1. Open the part in SolidWorks and click the SolidCAM tab.
2. Click New, choose Milling, then select the machine and coordinate system.
3. Click Operations, choose 2.5D Pocket, and pick the pocket floor face.
4. Set the tool, stepover, and depth, then click Save and Calculate.

**Gotcha:** Pocket boundaries must be closed contours on the selected face, or the operation rejects the geometry.

### Recipe 2: Simulate a Toolpath Before Posting

Verify material removal and catch collisions before sending code to the machine.

1. Right-click the operation in the CAM tree and choose Simulate.
2. Select the stock model and confirm fixture and tool holder display.
3. Run the simulation and check the collision and gouge report.
4. Use Show Toolpath to review rapid moves and link paths.

**Gotcha:** Simulation uses the stock defined in the Stock tab, so an undersized stock model hides real collisions.

### Recipe 3: Generate G-code with a Machine Post

Post the calculated toolpaths to a machine-specific G-code file.

1. Click GCode in the operations toolbar and select the post processor for your controller.
2. Choose the output folder and file name.
3. Select which operations to include in the post run.
4. Click Generate GCode and review the output in the editor window.
​
**Gotcha:** A post that does not match the controller's dialect produces code that loads but faults at cycle start.

### Recipe 4: Set Up a Turning Operation

Program a rough and finish turn on a SolidWorks revolved part.

1. Create a new Turning job and define the coordinate system at the spindle face.
2. Click Operations, choose Turning, then Rough and select the profile to machine.
3. Define the tool, feed, speed, and depth of cut.
4. Add a Finish operation on the same profile and calculate both.

**Gotcha:** The part must be revolved about the Z axis of the coordinate system, or turning operations fail to recognize the profile.

### Recipe 5: Save and Reuse a Machining Template

Capture tool, operation, and stock settings for use on similar parts.

1. Configure an operation fully, including tool, feeds, and clearance.
2. Right-click the job in the CAM tree and choose Save as Template.
3. Name the template and store it in the shared template folder.
4. On a new part, click Load Template and apply it after geometry selection.

**Gotcha:** Templates store geometry references, so selecting faces in a different order can break the inherited selections.

### Recipe 6: Export Stock and Setup for Verification

Send the stock and toolpath data to an external verification tool.
​
1. Right-click the job and choose Export, then select the STL or STEP option.
2. Choose whether to include stock, fixtures, and target part.
3. Set the output units to match the verification application.
4. Import the exported file into your verification software and compare.

**Gotcha:** Exporting without fixtures removes clamp geometry, so collisions with workholding will not appear.

## FAQ

### Can Solidcam run as a standalone application without SolidWorks?

No. Solidcam is an add-in that loads inside a running SolidWorks session, so SolidWorks must be installed and licensed on the same machine.

### Does Solidcam support mill-turn machines with multiple channels?

Yes, the mill-turn module handles synchronized channels, subspindle work, and turret operations when the machine definition includes them.

### How do I update a post processor after a machine change?

Open the post in the post processor editor, adjust the relevant blocks, save it under a new name, and reselect it in the GCode dialog for the job.

### Can I share jobs between workstations in the same shop?

Yes. Place the jobs, templates, and post folders on a network share and point the Solidcam file locations to that path on each workstation.

## Notes

Solidcam is a trademark of SolidCAM Ltd. SolidWorks is a trademark of Dassault Systemes SolidWorks Corporation. This page provides task guidance only and is not affiliated with or endorsed by either company. Feature names and dialog labels may differ between releases.

<!-- m:6480ff12b1 -->
