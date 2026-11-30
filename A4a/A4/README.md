# A4 – Structural Comparison Tool

Group 40 – Build managers

## About the tool

Group 40 has developed a Python based tool that compares the structural elements of an existing building with two different renovation proposals.

The main idea behind our tool is to make it easier to see what changes when a building is renovated, in our case focusing on the structural elements. Instead of going through each IFC model manually and collecting information about the different elements, our tool does this automatically. This gives us a clear overview of the structural changes and how much material is added or removed.

Our tool was developed as part of a collaboration with Team 41 and Team 42, who work with cost estimation and CO₂ analysis.

Since both groups need information about structural elements and material quantities, it made sense to create a common tool that provides this information. This way, the groups do not have to extract the same information separately and can work with a consistent dataset.

The results are exported as an Excel file, making the information easy to access, understand and use for further calculations without requiring knowledge of Python or IFC.

The tool focuses on the following structural elements:

- Beams (IfcBeam)
- Columns (IfcColumn)
- Structural and exterior walls (IfcWall)
- Slabs (IfcSlab)

Interior partition walls, doors and windows are excluded, as they are outside the structural scope of our analysis.

## Advanced Building Design

The tool can be used during the renovation design process, particularly when different design proposals need to be compared and evaluated.

Understanding how much material is added or removed is important when considering both the economic and environmental consequences of a renovation.

Rather than only looking at the total quantities of a building, our tool focuses on the differences between the existing building and the proposed designs.

The tool should be useful to:

- STR for understanding and comparing structural changes between design proposals.
- Cost analysts for estimating the costs associated with new and removed structural elements.
- Sustainability analysts for calculating the environmental impact of material changes.
- PM for comparing renovation alternatives and supporting decision making when choosing a final design/idea.
- BIM coordinators for sharing consistent information between different disciplines.

The tool is therefore not only intended for structural analysis but also as a connection between structural design, cost estimation and sustainability analysis.

## Input and model requirements

The tool currently works with three structural IFC models:

| IFC model | Description |
| --- | --- |
| B308X.ifc | Existing building/original model |
| 26-06-D-STR.ifc | Renovation proposal 1 |
| 26-09-D-STR.ifc | Renovation proposal 2 |

For the tool to provide reliable results, the IFC models should contain the following information:

- Correct IFC element classifications.
- Material information for structural elements.
- Element names and structural dimensions.
- Quantity information, such as length, area and volume.
- Consistent element identification between model versions.

During the development of the tool, we found that not all IFC models contained the same level of information. Some elements had missing quantity sets, while others had quantities stored in different properties.

To make the tool less dependent on complete quantity sets, we included geometry-based calculations as an alternative way of obtaining quantities when the information is not directly available in the IFC model.

## How the tool works

### 1. Load IFC models

The tool loads the existing building and the two renovation proposals using the IfcOpenShell Python library, the models are taken from previous students work from DTUlearn.

The existing building, B308x is used as our "OG model", and each renovation proposal is compared separately against it.

### 2. Extract structural elements

The tool goes through the IFC models and identifies the relevant structural elements.

Only the selected IFC classes are included in the analysis. This helps avoid unnecessary information from architectural and other non-structural elements.

### 3. Extract material information and quantities

For each structural element, the tool collects the following information:

- GlobalId
- IFC class
- Material
- Element type and dimensions
- Building storey
- Length (m)
- Area (m²)
- Volume (m³)

The tool first looks for quantities already available in the IFC model.

If the required information is missing, the tool attempts to extract or calculate the quantities using the geometry of the element.

All quantities are converted into consistent units so that the results can be used for further calculations.

### 4. Compare the models

Each renovation proposal is compared with the existing building to identify structural changes.

One of the challenges we encountered during development was that the GlobalIds were not consistent between the different IFC models.

Normally, a GlobalId can be used to identify the same element across different versions of a model. However, when these IDs change, it becomes more difficult to determine whether an element has actually been removed, added or retained.

This is an important limitation we were aware of and to consider when interpreting the comparison results.

### 5. Group structural elements

Instead of presenting every structural element separately in the main output, the tool groups similar elements according to their IFC class, material, type and relevant dimensions.

Beams and columns are also grouped according to their individual lengths.

For example, concrete columns with the same cross-section and length can be grouped together, while columns with different lengths are placed in separate groups.

This makes the output easier to read and reduces the amount of information that Team 41 and Team 42 need to process.

Detailed information about individual elements is still available in a separate Excel sheet.

### 6. Export results

Once the comparison and grouping are completed, the tool generates a separate Excel file for each renovation proposal.

The original IFC models are not modified during this process.

## Output

The generated Excel files can be found in the `output` folder:

- `changes_26-06-D-STR.xlsx`
- `changes_26-09-D-STR.xlsx`

Each Excel file contains the following sheets:

| Sheet | Description |
| --- | --- |
| Groups | An overview of grouped structural elements, including material, type, dimensions, element count and total quantities. |
| Elements | Detailed information about individual structural elements, allowing users to check where the grouped quantities come from. |
| Info | A summary of the analysis, including quantity sources, missing information and relevant warnings. |

The Groups sheet is the main output intended for Team 41 and Team 42, as it provides a more manageable overview of the structural quantities.

The Elements sheet can be used if more detailed information is needed or if a specific quantity needs to be checked.

The Info sheet helps users understand how the results were obtained and what uncertainties should be considered before using the data.

Our tool does not calculate costs or CO₂ emissions directly. Instead, it provides the structural information needed for these calculations, allowing the other groups to apply their own price lists and environmental data.

## How to run the tool

First, open the A4 folder in Visual Studio Code and check that the three IFC files are in the `models` folder.

We use IfcOpenShell to read the IFC files, pandas to work with the data and openpyxl to save the results in Excel.

If you don't have these installed yet, open the terminal and type:

pip install ifcopenshell pandas openpyxl

Then simply run:
python main.py

Once the code has finished running, you will find two Excel files in the `output` folder, one for each renovation proposal.

From there, you can open the Excel files and use the results without having to go through the IFC models yourself.

## Validation

During the development of the tool, selected structural quantities were manually checked using Blender/Bonsai.

This was done to better understand how quantities were stored in the IFC models and to check whether the extracted quantities were reasonable.

For example, we checked a concrete column with the following dimensions:

| Property | Value |
| --- | --- |
| Width | 200 mm |
| Depth | 240 mm |
| Length | 1.65 m |

The volume was calculated manually:

Volume = 0.20 × 0.24 × 1.65
Volume = 0.0792 m³


The calculated volume matched the quantity generated in Bonsai.

This example was used as a manual check of the quantity extraction method. However, it does not represent a complete validation of all structural elements in the models.


## Challenges and limitations

During the development of our tool, we came across a few challenges with the IFC models. Not all the information we needed was available or stored in the same way, so we had to find different ways of getting it.

### Missing quantity sets

Some of the structural elements were missing information about their length, area or volume. The elements were still visible in the 3D model, but their quantities were not available in the Quantity Sets.

To solve this, we made our code look for the information in different places.

First, we look in the Quantity Sets (Qsets):

```python
quantity_sets = el.get_psets(
    source,
    qtos_only=True,
    should_inherit=False,
)
```

If we cannot find the information there, we look in the Property Sets (Psets):

```python
properties = el.get_psets(
    source,
    psets_only=True,
    should_inherit=False,
)
```

If the information is still missing, we use the actual 3D geometry of the element.

We get the geometry directly from the IFC model using IfcOpenShell:

```python
created_shape = ifcopenshell.geom.create_shape(
    settings,
    item,
)

geometry = created_shape.geometry
```

From here, we can use some of the built-in functions from IfcOpenShell to calculate or estimate the missing quantities.

| Function | What we use it for |
| --- | --- |
| get_volume() | Calculating the volume of structural elements |
| get_x() | Estimating the length of beams and walls |
| get_z() | Estimating the height of columns |
| get_side_area() | Finding the projected side area of walls |
| get_footprint_area() | Finding the horizontal area of slabs |

For example, if the volume of an element is missing, we use:

```python
v = shape_util.get_volume(geometry)
```

This means that even if an element does not have complete Quantity Sets, we can still get useful information from its 3D geometry.

We also include the source of the quantities in our Excel output, so the user can see where the information came from.

One limitation is that geometry-based length and area calculations may not always be accurate for more complex or angled elements.

### Missing profiles and dimensions

Another challenge was that the dimensions of the structural elements were not always stored in the same place in the IFC models.

For example, the dimensions of a concrete column could be stored in its geometric profile or written directly in its name.

To work around this, we made our code look at different sources instead of relying on just one.

We use the following function to look for the geometric profiles of an element:

```python
profiles.extend(
    shape_util.get_profiles(item)
)
```

If the element has a rectangular profile, we can get the width and height directly from it:

```python
width = profile.XDim * scale * 1000
height = profile.YDim * scale * 1000
```

The dimensions are converted into millimetres so that they are presented consistently in our Excel output.

If we cannot find the dimensions in the profile, we also look at the element or type name using `re.search()`.

For example, an element name might contain:

- 200x240
- HEA200
- IPE300
- 200mm

This allows us to find dimensions, steel profiles and wall thicknesses that might not be available elsewhere in the IFC model.

Finding the correct dimensions is especially important for our tool, as we use this information to group similar structural elements together.

These solutions helped us extract more information from the IFC models without having to go through every element manually. However, the results still depend on how the information is stored in the models.


## Future improvements

- Improve the matching of elements between different IFC models.
- Improve quantity calculations for complex structural elements.
- Create a more direct connection between our tool and the cost and CO₂ analysis tools.
- double check to make sure everything is actually running according to plan

