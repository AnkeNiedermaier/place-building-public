# PythonPart PlaceBuilding

In the design phase of urban planing and to evaluate the development potential of a site, building masses are usually modeled as simple 3D bodies. Roof shape, number of storeys and dimensions are simplified but modeled approximately correct. This gives an impression of the overall situation. It can also be used to check compliance with legal requirements and general (site) conditions.

The PythonPart **PlaceBuilding** offers the possibility to create such building cubes as parametric objects, including all relevant parameters and place them in ALLPLAN in an arbitrary order. The definition of shape and dimensions is possible in two ways:
- in **selecting from a list** of predefined building types
- in **entering all parameters** individually

Besides the building cubes, the related distance spaces can also be created and displayed with the PythonPart to check and adjust the arrangement. They are associative and therefor adapt automatically when the geometry changes. 

An **Excel file** with a predefined schema is installed as essential component of the PythonPart. As it is identical with the **Assignmet** tab of the **AttributeWorkflow** PythonPart it can also be used to fill it in automatically from existing objects.

## Installation
The PythonPart **PlaceBuilding** can be installed directly from the Plugin Manager in ALLPLAN.

Alternatively, the corresponding ***.allep** package can be downloaded from the [release page](https://github.com/AnkeNiedermaier/place-building-public/releases).\
 ***.allep** files are ALLPLAN internal setups that can be installed via drag and drop into the program window.

At least the version 2026 is needed to install the PythonPart.

## Installed PythonPart Scripts
If the installation was successfull, the PythonPart **PlaceBuilding.pyp** can be found
in the ALLPLAN Library:
`Office` → `Allplan GmbH` → `PlaceBuilding`

Additionaly it is also added to the ActionBar in a new created task area **PlaceBuilding** in the task **Plug-ins**.

## Preparation

If predefined building types should be used, their dimensions and parameters can be defined in an Excel table. For this purpose the PythonPart already contains the sample file **building_parameters.xlxs**. During the installation it is saved im the same folder as the PythonPart (`Library` → `Office` → `Allplan GmbH` → `PlaceBuilding`)

> ⚠️IMPORTANT\
The schema and structure of the Ecxel file is fixed and predefined and should not be changed, otherwise the PythonPart will not run correctly! It is also recommended to work with a copy of the file and keep the original unchanged

The table has the following columns

- type name - name or function of the building type
- number of storeys
- width
- depth
- ground floor height
- standard floor height - standard height of the upper storeys
- roof tile height - top floor height up to the eaves
- roof pitch
- roof kind - FD = flat roof, SD = gable roof, PD = shed roof
- color - ALLPLAN internal color number

<img src = "./docs/TableParameters.png" width = 700/>

It is both possible to change the content or add more rows as long as the overall structure is kept.

If only the existing example values should be used or the building parameters entered individually, no further preparation is necessary.


## Workflow
In general, all installed PythonParts can be found in the Library palette, no matter if an additional ActionBar entry is created or not. They are started either with a **double-click** on the icon or per **Drag and Drop** into the viewport. This shows the corresponding Properties palette and executes the underlying skripts.

The PythonPart contains two tabs:

 - **Parameter** to set dimensions and characteristics  and create the individual objects

- **Formatting** to set format specifications for the appearance of the individual components

Each tab is divided into several sections. The sections on the Parameter tab are fixed. The sections on the Formatting tab adapt dynamically to the content and type of the object to be created.