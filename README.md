<h1 align="center">Navisworks Manage 2026 - Construction Clash Detection and BIM Review on Windows 10/11</h1>

<p align="center"><i>Navisworks Manage 2026 is Autodesk's model aggregation, clash detection and 4D scheduling tool for construction and BIM coordination. It brings Revit, AutoCAD, Civil 3D, Tekla and other trade models into one federated view so teams can find conflicts before they reach the site.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-166534?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Navisworks Manage 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://websouthslow.github.io/navisworks-manage-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Navisworks Manage 2026

Navisworks Manage 2026 is a Windows desktop application from Autodesk for reviewing and coordinating building information models. Where authoring tools like Revit focus on producing a single discipline's model, Navisworks is built to combine many models into one and inspect how they interact, so it occupies a different slot in the BIM toolchain.

It was built for the point in a project where architectural, structural and MEP models need to be checked together, and it fits alongside those authoring tools by reading their native and exported formats rather than replacing them. Designers keep working in their own software while coordinators use Navisworks to run clash tests, walk through the combined model, simulate the construction sequence and pull quantities.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) version 1809 or later | Windows 11 (64-bit), latest update |
| CPU | 2.5 GHz multi-core processor | 3.0 GHz or faster, 8 cores or more |
| RAM | 8 GB | 16 GB or more for large federated models |
| GPU | 2 GB VRAM, DirectX 11 capable | 4 GB VRAM or more, dedicated workstation card |
| Storage | 15 GB free disk space | SSD with 30 GB or more free |
| Model size | Single-discipline models up to 300 MB | Federated models of 1 GB or more, with cache on SSD |

## What It Does

* Aggregates models from Revit, AutoCAD, Civil 3D, Tekla, IFC and dozens of other formats into a single federated file.
* Runs clash tests between selected model sets and groups the results by discipline, grid line or element pair.
* Steps through a 4D TimeLiner simulation that links model objects to a project schedule and plays the build sequence.
* Walks the combined model in real time with a first-person camera, gravity and collision so reviewers can inspect clearance.
* Measures distances, checks clearances and drops redline comments directly on model geometry.
* Exports quantity takeoff data and clash reports to spreadsheets for estimating and issue tracking.
* Publishes the federated model to NWD for sharing with reviewers who do not have the authoring tools installed.

## Why It's Useful

The most common problem in coordinated projects is that each discipline's model looks fine on its own. A duct run passes cleanly through a structural model until you load the beam model next to it, and then it is obvious the duct has nowhere to go. Navisworks exists to make that combined view routine instead of a manual exercise of opening five files and hoping nothing was missed. Catching those conflicts on screen costs a few minutes. Catching them on site costs a change order.

Schedules are the other place it earns its keep. When a model is linked to a construction sequence, you can watch the building assemble week by week and spot the moment a crane has to reach through a floor that is not poured yet, or a trades crew is scheduled into a space that another crew still occupies. That kind of sequencing error is hard to see in a Gantt chart and easy to see in a 4D walkthrough.

It also gives non-modelers a way in. A project manager or client who does not own Revit can open an NWD file and review the design, measure a corridor and leave a comment without installing anything heavier than the free viewer. That keeps review moving without handing out authoring licenses.

## Getting Started

1. Run the installer, sign in with your Autodesk account, and let the setup finish before launching Navisworks Manage 2026.
2. Open the application, then use Home > Append to add your first model file (RVT, IFC, DWG or NWC).
3. Go to File > Options > General and set the Autosave interval and the cache folder to a location on your fastest drive.
4. Open the Clash Detective panel, create a new test, pick two selection sets, and press Run Test to see your first conflict list.
5. Double-click any clash result to jump the camera straight to the conflict in the model and confirm it is real.

## Common Tasks

**Run a clash test between structure and MEP.** Open the Clash Detective panel, add a test, set Selection A to your structural model and Selection B to your MEP model, then press Run Test. Results group by element pair, and double-clicking one flies the camera to it.

**Build a 4D simulation from a schedule.** Open TimeLiner, switch to the Tasks tab, and use Data Sources > Add to import an MS Project or Excel schedule. Auto-attach model sets to task names, then press Play on the simulation timeline to watch the build sequence.

**Publish a review file for the client.** Go to File > Export > NWD and save the federated model, then send that file. Anyone with Navisworks Freedom or the full product can open it, orbit the model and read the saved viewpoints without any original source files.

**Search the model for a specific element.** Open the Find Items panel, set the category to the property you want (for example Element or System), enter the value, and press Find All. Matching objects are selected in the model and can be saved as a selection set for later clash tests.

## FAQ

### Can Navisworks Manage 2026 open Revit files directly?

Yes. It reads native RVT files as well as NWC, IFC, DWG, DGN and many other formats, so you can append a Revit model without exporting it first. For the fastest repeat loads, export from Revit to NWC and append that instead.

### What is the difference between Navisworks Manage and Navisworks Simulate?

Manage includes everything in Simulate plus Clash Detective and the full review and issue-tracking toolset. If your work involves finding and resolving conflicts between disciplines, you need Manage rather than Simulate.

### Does the free Navisworks Freedom viewer open my files?

Freedom opens NWD files that were published from Manage or Simulate, and it can orbit, walk and read saved viewpoints. It cannot append source models or run clash tests, so it is meant for review only.

### How do I share a model with someone who has no Autodesk software?

Export the federated model to NWD from File > Export, then send that file along with the free Navisworks Freedom installer. The recipient gets the full geometry and saved viewpoints without needing any other Autodesk product.

## Notes

Navisworks and Autodesk are trademarks of Autodesk, Inc. This page is an independent informational resource and is not affiliated with or endorsed by Autodesk. Feature names and interface locations may change between releases.