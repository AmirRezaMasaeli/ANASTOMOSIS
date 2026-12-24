# ANASTOMOSIS Live

**Grow a network inside a boundary in Grasshopper.** Place the first hub, choose the destinations, and watch branches meet, form loops and shed redundant connections.

**Rhino 8 for Windows** · Grasshopper 1 · **AnaLive 0.5.0** · Preview

[**Download for Windows**](https://github.com/AmirRezaMasaeli/ANASTOMOSIS/releases/download/v0.5.0/AnaLive-0.5.0-rh8-win.zip)  ·  [Watch the 36-second demo](https://github.com/AmirRezaMasaeli/ANASTOMOSIS/releases/download/v0.5.0/AnaLive-Reel.mp4)  ·  [User guide](docs/Guide.md)  ·  [Release notes](https://github.com/AmirRezaMasaeli/ANASTOMOSIS/releases/tag/v0.5.0)

![The AnaLive controls alongside a network growing from one starting point to eleven hubs. Four loops remain at the end.](media/AnaLive.gif)

## From a waterfront plan to a design tool

ANASTOMOSIS began with a question about Muara Angke, North Jakarta. How could a waterfront path connect neighborhoods, fishing docks and ecological islands while keeping alternative routes open?

AnaLive turns that question into a design exercise. The designer sets the site and destinations. The component grows the connections and returns editable centerlines and closed outlines. Compare options for circulation before choosing deck widths, levels or structure.

## First run

1. Download **AnaLive-0.5.0-rh8-win.zip** from [Releases](https://github.com/AmirRezaMasaeli/ANASTOMOSIS/releases/tag/v0.5.0). Extract the archive.
2. In Grasshopper, open **File → Special Folders → Components Folder**. Keep the folder open and close Rhino.
3. Copy **AnaLive.gha** into that folder. Restart Rhino 8 and launch Grasshopper.
4. Double-click the canvas, search for **AnaLive** and place one component. Leave all three inputs empty and press **Play**.

The built-in demo needs no other add-ons or wiring. At 100% growth, look for **11 of 11 hubs** and **4 loops**. For help with installation, see the [troubleshooting notes](docs/Guide.md#troubleshooting).

## Four sites, one set of controls

![Network studies on circular, U-shaped, triangular and organic boundaries. Each study uses the same seed and target counts.](media/Site-Studies.png)

Open [Site-Studies.3dm](examples/Site-Studies.3dm) in Rhino. Click **Pick boundary** in AnaLive, select one curve and choose **Auto**. Use these values for each of the four curves.

| Hubs | Tips | Loops | Width | Seed |
| ---: | ---: | ---: | ---: | ---: |
| 24 | 245 | 8 | 125% | 379 |

Try the U-shaped site first. Follow the route around the central opening, then compare it with the circle. Change only **Loops** to zero to see which connections carried the alternatives.

## How growth works

The model combines directional growth inspired by [Runions et al. (2005)](https://algorithmicbotany.org/papers/venation.sig2005.html) with a flow-dependent response inspired by [Tero et al. (2010)](https://doi.org/10.1126/science.1177894). AnaLive adds its own rules for shortcuts, smoothing and pruning. **Play** replays the calculated stages. [Read about the model and its limits](docs/Guide.md#model-and-limits).

Use these results for early design studies. Flow is a relative model value. Width controls the drawing. Engineering design and site performance require independent analysis.

## Origins & Credits

### Architectural Concept — Competition Team

The original concept of **ANASTOMOSIS — The Living Continuum** emerged through a collaborative design process for the 2026 Architecture and Innovation Competition organized by the Jacques Rougerie Foundation.

The conceptual framework and its underlying spatial strategies were developed collectively by the following team members.

- **Amirreza Masaeli**
- **Arefeh Babakordi**
- **Isun Azariranjpour**
- **Negar Hashemolhosseini**

### Computational Design & Plugin Development

Building on the team’s shared vision, **ANASTOMOSIS Live** was developed by Amirreza Masaeli as a Grasshopper plugin to further explore the generative potential of the original architectural concept.

## Feedback

[Open an issue](https://github.com/AmirRezaMasaeli/ANASTOMOSIS/issues/new) with your Rhino build, input settings, expected result and a screenshot. Share a small example boundary only if you have permission to publish it.

This repository distributes documentation and example geometry. The compiled plug-in is available under Releases. Its source is private. [Third-party notices](THIRD-PARTY-NOTICES.txt)
