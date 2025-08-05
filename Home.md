Welcome to the COMET wiki!
**[[Miniscope V4 Wiki](https://github.com/Aharoni-Lab/Miniscope-v4/wiki)] [[Miniscope DAQ Software Wiki](https://github.com/Aharoni-Lab/Miniscope-DAQ-QT-Software/wiki)] [[Miniscope DAQ Firmware Wiki](https://github.com/Aharoni-Lab/Miniscope-DAQ-Cypress-firmware/wiki)] [[Miniscope Wire-Free DAQ Wiki](https://github.com/Aharoni-Lab/Miniscope-Wire-Free-DAQ/wiki)] [[Miniscope-LFOV Wiki](https://github.com/Aharoni-Lab/Miniscope-LFOV/wiki)][[2021 Virtual Miniscope Workshop Recording](https://sites.google.com/metacell.us/miniscope-workshop-2021)]**

**COMET:**
Large field-of-view miniature microscope for rats and larger animals. 
<p align="center">
  <img align="center" width="433" height="343" src="https://user-images.githubusercontent.com/44171252/141358170-10a967a7-eaca-48de-96f8-a1d3fa247509.jpg">
</p>
The goal of this Wiki, and the Miniscope project in general, is to help advance and disseminate miniature microscopy technology to the neuroscience community. While the Miniscope platform described here is not an off-the-shelf commercial solution, we have focused on making it as easy as possible for any neuroscience lab to build, use, and modify, requiring no soldering and only simple hands-on assembly. The Miniscope project, Miniscope repositories, and Miniscope.org are ongoing projects and will be routinely updated over the coming months and years.
<p align="center" dir="auto">
<p dir="auto">The Miniscope_LFOV is designed to extend the capabilities of the UCLA Miniscope for head-fixed imaging in mice, and head-free imaging to larger rodents and non-human primates. This system is capable of multiple imaging configurations, including deep brain imaging using implanted optical probes and cortical imaging through cranial windows. Some feature highlights are listed below.</p>

<ul dir="auto">
### Specfications
- **Field of View**: up to 10-mm in diameter
- **Resolution**: single cell_ resolution
- **Working Distance**: ~5mm working distance
- **Illumination**: Optimized led ring excitation for even illuminiation across the field of view
- **Optics**: customized optical system for miniature abberations across the field of view
- **Photo-Bleaching**: _Low photo-bleaching_ even after _two hours of continuous imaging_
- **Weight**: 3.75 grams_
- **Impact on Subjects**: Combined with intergrated active commutator(Torque-free),essentially there is _no impact on the free behavior_ of mice even during _two hours_ of continuous imaging
- **Orientation Sensor**: Absolute head orientation sensor
- **Focal Adjustment**: electronic focal adjustment(optional)
- **Imaging Performance**: _stable_ imaging performance even in the _electroshock_ paradigm and  _two hours_ of continuous imaging paradigm
</ul>

The Miniscope LFOV is the head-mounted miniature microscope part of the UCLA Miniscope imaging platform. The MiniLFOV interfaces to a Miniscope DAQ Box through a thin, flexible 50Ohm coaxial cable. The Miniscope DAQ Box needs to be programmed with the MiniLFOV DAQ firmware which can be found in the Built_Firmware folder of the Miniscope DAQ Firmware repository. The DAQ Box then connects to a Windows computer over USB3 and the computer needs to be running the Miniscope DAQ Software.

## How to build and use the Miniscope LFOV
The MiniLFOV platform consists of 1) the head-mounted Miniscope LFOV, 2) Miniscope DAQ Software, and a 3) Miniscope DAQ box running 4) Miniscope DAQ Firmware. Below is how we suggest you get familiar with these projects and links to everything you need to get up and running:
### 1) Getting familiar with this wiki and the Miniscope LFOV.

* Visit the [Part List](https://github.com/Aharoni-Lab/Miniscope-LFOV/wiki/Part-List) page to understand what the MiniLFOV is built from.
* Visit the Miniscope [Part Procurement](https://github.com/Aharoni-Lab/Miniscope-LFOV/wiki/Part-Procurement) and [Buyer's Guide](https://github.com/Aharoni-Lab/Miniscope-LFOV/wiki/Buyer's-Guide) pages for some suggested ways of procuring the necessary parts to build a MiniLFOV. Much of the Miniscope is constructed from off the shelf parts and optics but there are some custom components, namely the Miniscope body parts and the Miniscope Rigid-Flex PCB. This repository provides everything you need to fabricate these custom components yourself but we are also working with open-source distribution companies to try and make these custom components available from multiple sources at affordable pricing.
* Visit the [Assembly](https://github.com/Aharoni-Lab/Miniscope-LFOV/wiki/Assembly)guide to understand how to assemble a MiniLFOV.
* Visit the [Initial Testing of Assembled Miniscope](https://github.com/Aharoni-Lab/Miniscope-LFOV/wiki/Initial-Testing-of-Assembled-Miniscope) to read how to validate your system before imaging in animals.
* For additional questions and help, visit the [Getting Help](https://github.com/Aharoni-Lab/Miniscope-LFOV/wiki/Getting-Help) page.

### 2) Getting familiar with the Miniscope DAQ Software
* Visit the [Miniscope-DAQ-QT-Software](https://github.com/Aharoni-Lab/Miniscope-DAQ-QT-Software) Repository,
* Visit the [Miniscope-DAQ-QT-Software Wiki](https://github.com/Aharoni-Lab/Miniscope-DAQ-QT-Software/wiki) 
* Visit the [Miniscope DAQ Software Releases](https://github.com/Aharoni-Lab/Miniscope-DAQ-QT-Software/releases) Page
### 3) and 4) Getting familiar with the Miniscope DAQ Box
The MiniLFOV works with all previously released Miniscope DAQ Boxes and PCBs. All you need to do is make sure the DAQ Box's firmware is up-to-date with the newest Miniscope DAQ Firmware.
* Information on the Miniscope DAQ Box can be found at the [DAQ Hardware](https://github.com/Aharoni-Lab/Miniscope-LFOV/wiki/DAQ-Hardware) page on this Wiki as well as on [Miniscope.org](http://miniscope.org/) here.
### Additional Information