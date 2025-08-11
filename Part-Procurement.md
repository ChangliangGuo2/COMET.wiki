In this repository we have included everything you need to source, fabricate, and assembled MiniLFOV however you choose. While much of the system can be built with off the shelf commercial component, it also requires custom Miniscope body parts and a custom [Rigid Flex PCB](https://github.com/Aharoni-Lab/Miniscope-LFOV/wiki/Rigid-Flex-PCB). Below is a part procurement guide that outlines possible options for sourcing all the necessary Miniscope parts listed in the [Part List](https://github.com/Aharoni-Lab/Miniscope-LFOV/wiki/Part-List) page on this wiki.

**We have also put together a Miniscope Buyer's Guide for information about acquiring MiniLFOV assembly kits, fully assembled MiniLFOV, Miniscope DAQ's, and accessoriers. This is generally the avenue most research should take when setting up Miniscopes in a lab.**

A Note on the Open-Source Nature of the Miniscope Project: With the Miniscope project being an open-source project, any person, group, or company has the option of putting together and selling any part of this system. While this has generally resulted in mostly well put together parts and system for previous Miniscopes released, there is always the risk that some groups/companies will supply less-than-adequate components/systems. We try to work with open-source distribution groups and commercial companies interested in distributing parts of our system to make sure the work/support/systems they provide are up to the standards the neuroscience community expects. In the procurement guide below, we try to list as many avenues as possible of getting high-quality components for Miniscopes. If you know of, or have questions about, other sources of components/systems feel free to ask us about them on the [Miniscope Discussion Forum](https://groups.google.com/g/miniscope).

# Part Procurement Guide
By the time you reach the end of this guide, you will have ordered or purchased everything needed to assemble and use a MiniLFOV. You should cross-reference the [Part List](https://github.com/Aharoni-Lab/Miniscope-LFOV/wiki/Part-List) page as there likely is some complimentary information there.

## Computer
Requirements and suggestions:

* Currently the [Miniscope DAQ Software](https://github.com/Aharoni-Lab/Miniscope-DAQ-QT-Software) runs on Windows and Linux. The software has been written in QT and uses OpenCV, therefore it likely can be built for other operating systems without too much effort.
* Requires a USB3 port
* The number of cores/threads needed to run the Miniscope Software will depend on the number of devices you plan on streaming data from and the data compression you plan on using. For light loads, a mid-priced laptop or better should be fine.
* In the past, we had generally used MacBook Pro's running Windows through Bootcamp for Miniscope acquisition but we have noticed that a specific configuration of Bootcamp + Windows does not play well with the new Miniscope DAQ Software. Therefore we suggest currently staying away from Mac's running Windows.
* If you do not need portability in your computer, a standard desktop should be able to handle the Miniscope Software without issue.

## Miniscope DAQ PCB/Box
A Miniscope connects to a computer through a Miniscope DAQ PCB/Box. We are in the process of developing new Miniscope DAQs but currently you will use the already released Miniscope DAQ (Version 3.x) for the MiniLFOV. This means that if your lab currently uses Miniscopes, you just need to upload new [Miniscope DAQ Firmware](https://github.com/Aharoni-Lab/Miniscope-DAQ-Cypress-firmware) to the DAQ to enable MiniLFOV support.

The Github Repo for the Miniscope DAQ v3.2 can be found [here](https://github.com/daharoni/Miniscope_DAQ_PCB). This is only needed if you plan on fabricating, assembling, or modifying the DAQ yourself.

Most users do not have a need to modify the DAQ and would prefer directly purchasing an assembled, programmed, and tested Miniscope DAQ. Below are link(s) to distribution companies that keep a stock of fully assembled Miniscope DAQs:

[Updated Minsicope DAQ from OEPS](https://open-ephys.org/miniscope-daqs). This is our preferred DAQ as it comes with a few additional improvements over the Miniscope DAQ v3.2. These improvements can be found on the OEPS site.
[Miniscope DAQ PCB from LabMaker](https://www.labmaker.org/products/daq-pcb). LabMaker also sells a Miniscope DAQ in a box for substantially more. We suggest only getting the assembled and tested PCB from them and find a Miniscope DAQ box elsewhere. One place to get a 3D printed DAQ box is [here](https://www.shapeways.com/product/W36FP33SB/daq-box-fpd-linkv3-2).

## MiniLFOV Components
### Fully Assembled MiniLFOVs and Assembly Kit Options
We have be working with the Open Ephys Production Site (OEPS) to put together a MiniFLOV Assembly Kit that contains everything you need to build a MiniLFOV. Importantly, all components in this Assembly Kit are initially vetted by the Miniscope Team and fully validated and tested by OEPS. They have put in great effort to keeping the cost of the Assembly Kit down while still being able to back the Kits with part replacement and support.

We would highly recommend this option as the Assembly Kit has the backing of OEPS, you will be supporting open-source distribution, you only need to go to one vendor for everything needed, and the components in the kit have been vetted by the Miniscope Team.

If instead, you want to acquire each individual component separately, follow the guide below.

**If you want to procure MiniLFOV components individually, see below:**
### Individual Components: Rigid-Flex PCB
The Rigid-Flex PCB of the MiniLFOV is definitely the most difficult item to source for the system. We are working on finding distribution sources that will keep this PCB in stock at reasonable pricing and expect the PCB to start to become available in 2022.

This repository contains the KiCad design files, gerbers, BOM, and pick and place files if you want to get the Rigid-Flex PCB fabricated and assembled yourself. More information on its specifications can be found on the [Rigid Flex PCB](https://github.com/Aharoni-Lab/Miniscope-LFOV/wiki/Rigid-Flex-PCB) page.

### Individual Components: Miniscope Module Bodies
The Miniscope body is composed of:

<table role="table">
<thead>
<tr>
<th>Quantity</th>
<th>Part Name</th>
<th>Material</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>Objective Module Body</td>
<td>resin</td>
</tr>
<tr>
<td>1</td>
<td>Emission Module Body</td>
<td>resin</td>
</tr>
<tr>
<td>1</td>
<td>Sensor Module Body</td>
<td>resin</td>
</tr>
<tr>
<td>1</td>
<td>Cover</td>
<td>resin</td>
</tr>
<tr>
<td>1</td>
<td>Spacer</td>
<td>resin</td>
</tr>
<tr>
<td>1</td>
<td>L5 Holder</td>
<td>resin</td>
</tr>
<tr>
<td>1</td>
<td>Cable Holder</td>
<td>resin</td>
</tr>
</tbody>
</table>

In addition you will need MiniLFOV baseplates for mounting the Miniscope to the animal's skull and a Protective Cap to protect the GRIN lens. 
<table role="table">
<thead>
<tr>
<th>Quantity</th>
<th>Part Name</th>
<th>Material</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>Baseplate</td>
<td>resin</td>
</tr>
<tr>
<td>1</td>
<td>Protective Cap</td>
<td>resin</td>
</tr>
</tbody>
</table>

Fusion and .STL files are included in this repository. It you get these machined yourself, you need to make sure the fit of the 3mm and 4mm lenses are a press-fit. You also need to make sure the base plate fit is a slip-fit.

3D Printing Options: We have had decent success 3D printing them on a Formlabs Form3 printer using their black resin.

### Individual Components: Glass Lenses
We have tested the MiniLFOV using lenses from Edmund Optics. Below is the standard optical stack for the MiniLFOV. It will result in 3.1 X 2.3 mm field-of-view diameter and 1.9mm working distance. For other lens stack options visit the [Lens Configurations](https://github.com/Aharoni-Lab/Miniscope-LFOV/wiki/Lens-Configurations) page.


<table role="table">
<thead>
<tr>
<th>Lens Number</th>
<th>Vendor</th>
<th>Part Number</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>Edmund Optics</td>
<td><a href="https://www.edmundoptics.com/p/625mm-dia-x-60mm-fl-mgfsub2sub-coated-achromatic-doublet-lens/5815/" rel="nofollow">45-345</a></td>
<td>6.25mm diameter, 60mm FL achromat used in the objective module</td>
</tr>
<tr>
<td>1</td>
<td>Edmund Optics</td>
<td><a href="https://www.edmundoptics.com/p/9mm-diameter-x-12mm-efl-aspherized-achromatic-lens/10162/" rel="nofollow">49-656</a></td>
<td>9mm diameter, 12mm FL aspherized achromat used in the objective module</td>
</tr>
<tr>
<td>1</td>
<td>Edmund Optics</td>
<td><a href="https://www.edmundoptics.com/p/9mm-dia-x-27mm-fl-mgfsub2sub-coated-achromatic-doublet-lens/5583/" rel="nofollow">45-092</a></td>
<td>9mm diameter, 27mm FL achromat used in the objective module</td>
</tr>
<tr>
<td>1</td>
<td>Edmund Optics</td>
<td><a href="https://www.edmundoptics.com/p/125mm-diameter-x-14mm-efl-aspherized-achromatic-lens/10164/ " rel="nofollow">49-658</a></td>
<td>12.5mm diameter, 14mm FL aspherized achromat used in the emissioin module</td>
</tr>
<tr>
<td>1</td>
<td>Edmund Optics</td>
<td><a href="https://www.edmundoptics.com/p/120mm-diameter-x48-fl-mgfsub2sub-coated-plano-concave-lens/5531/ " rel="nofollow">45-019</a></td>
<td>12.0mm diameter, -48mm MgF2 Coated, Plano-Concave Lens used in the emission module</td>
</tr>
</tbody>
</table>
### Individual Components: Electrowetting Lens
To adjust the focus on the Miniscope from software, the MiniLFOV uses an electrowetting lens from Varioptics/Corning. For largish quantities (20+) you can contact Varioptics directly and request part number "Corning Arctic 58N".
<table role="table">
<thead>
<tr>
<th>Lens Number</th>
<th>Vendor</th>
<th>Part Number</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>Varioptics/Corning</td>
<td><a href="https://www.corning.com/worldwide/en/products/advanced-optics/product-materials/corning-varioptic-lenses/corning_varioptic_lenses_introduces_new_a-58n_variable_focus_liquid-lens.html " rel="nofollow">Corning Arctic 58N</a></td>
<td>Corning® Varioptic® Lenses introduces new A-58N variable focus liquid lens</td>
</tr>
</tbody>
</table>

### Individual Components: Optical Filters
You will need to get 3 optical filters for the MiniLFOV. These are standard GCaMP/GFP filters but they need to be diced to a small, custom size. We recommend getting these lenses from Chroma as they are very familiar with the Miniscope project and often keep these custom diced filters in stock. You can also ask Chroma to dice most of the filters they sell if you want to image other wavelengths.
<table role="table">
<thead>
<tr>
<th>Quantity</th>
<th>Vendor</th>
<th>Part Number</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>Chroma</td>
<td>ET470/40x</td>
<td>4mm x 4mm x 1.1mm excitation filter. Make sure to say this size in the request</td>
</tr>
<tr>
<td>1</td>
<td>Chroma</td>
<td>ET525/50m</td>
<td>10mm x 10mm x 1mm emission filter. Make sure to say this size in the request</td>
</tr>
<tr>
<td>1</td>
<td>Chroma</td>
<td>T500spxr</td>
<td>14mm x 10mm x 1mm dichroic filter. Make sure to say this size in the request</td>
</tr>
</tbody>
</table>
Contact Dick Steward (<a href="mailto:dstewart@chroma.com">dstewart@chroma.com</a>) to get a quote from Chroma.
### Individual Components: Coaxial Cable and Connectors
Any 50ohm coaxial cable will work with the Miniscope system but we recommend using a thin flexible coax cable. It is also important to note, the thinner the coax cable the shorter the maximum cable length can be. This is due to two things, thinner cables have a higher resistivity which causes a larger voltage drop across the cable and thinner cables have more signal attenuation at high frequencies.
<table role="table">
<thead>
<tr>
<th>Quantity</th>
<th>Vendor</th>
<th>Part Number</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>~10ft</td>
<td>Cooner Wire</td>
<td>CW2040-3650SR</td>
<td>This is our recommended coax cable. It is 1.1mm in diameter and both strong and flexible</td>
</tr>
<tr>
<td>~5ft</td>
<td>Mouser</td>
<td>538-50MCX-37</td>
<td>This is an extremely thin coax cable. Generally it will work up to about 5ft in length.</td>
</tr>
</tbody>
</table>

### Individual Components: Screws
<table role="table">
<thead>
<tr>
<th>Quantity</th>
<th>Vendor</th>
<th>Part Number</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>12</td>
<td>McMaster-Carr</td>
<td>96817a704</td>
<td>M1 thread-forming screws</td>
</tr>
<tr>
<td>8</td>
<td>McMaster-Carr</td>
<td>92196A052</td>
<td>18-8 Stainless Steel Socket Head Screw, 0-80 Thread Size</td>
</tr>
<tr>
<td>2</td>
<td>Thorlabs</td>
<td>SS4S025</td>
<td>4-40 Stainless Steel Setscrew, 1/4" Long</td>
</tr>
</tbody>
</table>

## Helpful Tools