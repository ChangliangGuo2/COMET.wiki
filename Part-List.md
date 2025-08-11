## Rigid-Flex PCB
The Rigid-Flex PCB holds all the on-board electronics needed for the MiniLFOV. It contains a U.FL coax connector, voltage regulators, serializer, CMOS imaging sensor, BNO055 head orientation sensor, excitation LED and driver, and electrowetting lens driver. If you need to do any soldering rework on this board, it should be baked at 120 degrees C for at least 2 hours before hand.

The KiCad, BOM, gerbers, and Pick and Place files are provided in this repository. More details can be found on the [Rigid Flex PCB](https://github.com/Aharoni-Lab/Miniscope-LFOV/wiki/Rigid-Flex-PCB) page.

## Optical Filters
The majority of the documentation for the MiniLFOV is centered around imaging neural activity using GCaMP. That being said, by swapping out the LED and filter set, the Miniscope is capable of imaging most fluorophores. Most filter manufacturers can dice any of their filters to custom sizes, just remember the standard MiniLFOV design was designed to work with 1mm thick filters. Thinner or thicker filters might require additional modification.

### Excitation Filter
<img align="right" width="200" src="https://github.com/Aharoni-Lab/Miniscope-v4/raw/master/img/Componets/Filter_4mmx4mm_Excitation.PNG">
The excitation filter is a 4mm x 4mm x 1.1mm band-pass optical filter used to narrow the spectrum of the excitation LED. For exciting GCaMP's we suggest using:

* Vendor: Chroma
* Part Number: ET470/40x
* Note: Diced to 4mm x 4mm in size
<br clear="all">

### Emission Filter
<img align="right" width="200" src="https://github.com/Aharoni-Lab/Miniscope-v4/raw/master/img/Componets/Filter_4mmx4mm_Emission.PNG">
The emission filter is a 10mm x 10mm x 1mm long-pass or band-pass optical filter used to block out any remaining excitation light from the imaging sensor. For imaging GCaMP's fluorescence we suggest using:

* Vendor: Chroma
* Part Number: ET525/50m
* Note: Diced to 10mm x 10mm in size
<br clear="all">

### Dichroic
<img align="right" width="200" src="https://github.com/Aharoni-Lab/Miniscope-v4/raw/master/img/Componets/Filter_4mmx6mm_Dichroic.PNG">
TThe dichroic is a 14mm x 10mm x 1mm filter used to reflect short, excitation wavelengths and pass longer, emission wavelengths. For imaging GCaMP's fluorescence we suggest using:

* Vendor: Chroma
* Part Number: ET500spxr
* Note: Diced to 14mm x 10mm in size
<br clear="all">

## Lenses
### Achromatic Lenses
Three achromatic lenses make up the majority of the optical imaging path. Three achromatic lenses L1 (d=6.25 mm, focal length=60 mm, #45-345, Edmund Optics), L2-1 (d=9 mm, focal length=12 mm, #49-656, Edmund Optics), and L3-1 (d=9 mm, focal length=27 mm, #45-092, Edmund Optics) are used to build the 1.8-mm-WD objective module with a 3.5 mm tall spacer placed between L2-1 and L3-1. One aspherical lens (d=12.5 mm, focal length=14 mm, #49-658, Edmund Optics) and a concave lens (d=12 mm, focal length=-48 mm, #45-019, Edmund Optics) with a lens holder are placed into the emission module body to form the tube lens of the MiniLFOV. For more information on that visit the Lens Configurations page. Below outlines the standard configuration which achieves single cell resolution, ~3.1mm X 2.3mm diameter FOV, and 1.9mm working distance:
<br clear="all">
<img align="right" width="800" src="https://github.com/Aharoni-Lab/Miniscope-LFOV/blob/main/img/Componets/Achromatic%20Lenses.png">
<br clear="all">

### Concave Lenses
<img align="right" width="250" src="https://github.com/Aharoni-Lab/Miniscope-LFOV/blob/main/img/Componets/step_45019%20v1%20v1.png">
<p>Three achromatic lenses make up the majority of the optical imaging path. Two of these lenses are 3mm diameter lenses and sit in the Objective Module, the third is a 4mm lens in the Emission Module and acts as a focusing tube lens. By mix and matching the focal lengths of the two lenses in the Objective Module, a range of working distances and fields-of-view can be achieved. For more information on that visit the <a class="internal present" href="/Aharoni-Lab/Miniscope-v4/wiki/Lens-Configurations">Lens Configurations</a> page. Below outlines the standard configuration which achieves single cell resolution, ~1mm diameter FOV, and ~1mm working distance:</p>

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
The electrowetting lens (EWL) provides electronic focal length adjustment controllable through the Miniscope DAQ Software. The range of focal length adjustment depends on the other optics used in the optical path. When using the standard MiniLFOV optical configuration, this EWL provides +/-150um of adjustment. The EWL can be purchased from multiple vendors.
<p align="right">
  <img align="right" width="244" height="182" src="https://github.com/Aharoni-Lab/Miniscope-LFOV/blob/main/img/Componets/Tunable%20Lens%2058N_04272020%20v5.png">
</p>

* Manufacturer: Corning (Varioptics)
* Part Number: Corning Arctic 58N
* Description: The A-58N lens is designed specifically for variable focus products needing a large clear aperture and high optical quality; such as optical instruments for life sciences, ophthalmology, scientific instruments, and microscopes. The new large aperture lens features 15 diopters of dynamic range, 7 cm focus ability, and offers the same low power consumption, high shock resistance, and fast-focus ability 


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

## Cabling and Connectors
### Coaxial Cable
Just like previous Miniscopes, the MiniLFOV uses a 50Ohm coaxial cable for power, communication, and data. Any 50Ohm coax cable should work with the system but, in general, the thinner the cable, the shorter it must be. For a rough guideline: a 0.3mm diameter coax cable like cannot be longer than 5 ft, a 1mm diameter coax cable can likely function at lengths over 15 feet.

Our go-to coax cable for freely behaving experiments (with a good trade off between weight, size, flexibility, and robustness) is:

* Vendor: Cooner Wire (can be purchased at other places too)
* Part Number: CW8251
* Description: Coax cable. 36AWG 26/50SPC TRANSCUCENT PFA TO .016" NOM. O.D. 44AWG SPC SHIELD WITH .010" WHITE SILICONE RUBBER JACKET TO .045" NOM O.D.
For thinner cabling, mouser sells a 0.3mm diameter Molex coax cable that works well:

* Vendor: Mouser (others)
* Mouser Part Number: 538-50MCX-37
* Part Number: 100065-0023
* Description: Coaxial Cables 42AWG PFA, 50 OHM MICRO COAX, PER FT

### Hirose U.FL Connector
<p align="right">
  <img align="right" width="200" src="https://github.com/Aharoni-Lab/Miniscope-LFOV/blob/main/img/Componets/Hirose_U_FL_Connector.PNG">
</p>
The Rigid-Flex PCB has been designed to accept both a directly solder coax cable as well as a Hirose U.FL miniature coax connector. Since Rigid-Flex PCBs often need to be baked at 120 degrees C for a few hours before doing any soldering on them, we highly recommend using a connectorized coax cable instead of directly soldering one to the PCB. The advantage is a connectorized cable can be swapped out quickly if damaged. It is important to use the Hirose version of a U.FL connector as other manufacturers' connectors seem to not fit as snugly.

* Manufacturer: Hirose
* Vendor: Digikey, Mouser
* Part Number: U.FL-PR-SMT2.5-1(10)
* Description: RF Connectors / Coaxial Connectors U.FL SMT PLUG F CONTACT 50OHM
* Important Note: These connectors are not designed to be repeatedly connected and disconnected. We suggest you keep connecting/disconnecting to a minimum and treat the connector/cable as part of the MiniLFOV, only swapping it out if the cable gets damaged.
Hirose sells other U.FL connectors that will also work, some that come already connected to a coax cable (flexibility of cable may not be great though).

### Coax to SMA Connector
One end of the coax cable will connect to the V4 Minsicopes, the other end needs to have an SMA connector so it can connect to the Minsicope DAQ Box. There are many ways of connectorizing a coax cable with an SMA connector but since you will likely be using thin, less standard coax cables, we have designed a simple PCB to help facilitate this connectoriztion. You can find the PCB here:

[Order from OSH Park](https://oshpark.com/shared_projects/xtQGQ32E)

You will also need a side mount SMA connector:

Vendor: Digikey Part Number: CONSMA013.062-ND

## Other Items
### Screws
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

## Additional Tools
T2 Torx Screw Driver for M1 thread-forming screws:

* Vendor: McMaster
* Part Number: 52995A24
Filter paper or Kim Wipes