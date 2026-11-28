# DeepLabCut for KAIST

Adapted from [DeepLabCut](https://github.com/DeepLabCut/DeepLabCut) for the Synaptic Brain Dysfunctions Lab at KAIST, South Korea.

The fork began as an adaptation of DeepLabCut 1.0 and was later updated for the 2.0 series. The package here reports version `2.0.3` and builds on [upstream commit `195c32e`](https://github.com/DeepLabCut/DeepLabCut/commit/195c32e3aa05fce46c57639e238ab3525682ccb8).

[View the published tracking example (Figure 1B)](https://elifesciences.org/articles/74998/figures#fig1)

## What this fork adds

- Labeling and refinement changes for linear-chamber recordings, including a **Down Arrow** shortcut to restart labeling.
- Adjusted training settings and memory handling for the lab's recordings.
- Project configurations, example notebooks, Korean guides, and C++ utilities for cleaning up generated files.

## Windows setup

1. Install the original DeepLabCut package in a dedicated Anaconda environment. Follow the [Korean setup guide](deeplabcut/Desktop_Files/Deeplabcut%20Guide/시작하기.txt) for this version.
2. Copy this fork's `deeplabcut/` folder into `Lib/site-packages/` in that environment, replacing the installed `deeplabcut/` folder.
3. Copy the files you need from [`Desktop_Files`](deeplabcut/Desktop_Files) to your desktop. Set the video paths in the project configuration to point to your own recordings.

## Guides and examples

- [Korean guides](deeplabcut/Desktop_Files/Deeplabcut%20Guide) for setup, training, and analysis
- [DeepLabCut workflow diagram (Figure 2)](https://static1.squarespace.com/static/57f6d51c9f74566f55ecf271/t/5eab5ff7999bf94756b27481/1588289532243/NathMathis2019.pdf#page=3)
- [LinearChamber](deeplabcut/Desktop_Files/LinearChamber-KAIST-2018-11-19) and [LinearChamber2](deeplabcut/Desktop_Files/LinearChamber2-KAIST-2019-01-07) project configurations
- [Jupyter notebooks](deeplabcut/Desktop_Files/projects), including a demo for your own data

## Contact

For questions about this fork, email [timegate@kaist.ac.kr](mailto:timegate@kaist.ac.kr).

See [LICENSE](LICENSE) for the software license.
