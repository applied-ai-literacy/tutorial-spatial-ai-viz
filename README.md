# Spatial AI Mapping and Visualization  

![Version: v1.0](https://img.shields.io/badge/version-v1.0-blue.svg)
![Status: Published](https://img.shields.io/badge/status-published-brightgreen.svg)

*Accessibility verified: screen-reader friendly, plain-language compliant*

Built as part of the [Applied AI Innovation and Research Enablement (AIRE) program](https://github.com/aire-program).

Maps are more than data—they tell stories about place, power, and perspective.  
This tutorial introduces how to visualize and analyze spatial data using **Power BI**, its **Azure Maps visual**, and **Excel**. You’ll learn to plot locations, explore patterns, and reflect critically on the ethics of spatial representation.  
By the end, you’ll understand how to use Microsoft-first tools to interpret spatial relationships responsibly—balancing visual clarity with cultural and ethical awareness.

## What You’ll Learn
- Import and prepare geospatial data using **Excel**.  
- Visualize locations, patterns, and clusters with the **Azure Maps visual** in Power BI.  
- Add boundaries to your map with a **reference layer**.  
- Evaluate and discuss spatial bias, representation, and context.  
- Record insights and ethical reflections in [`/deliverables/REFLECTION.md`](deliverables/REFLECTION.md).

## Tools You’ll Use
- **Azure Maps visual in Power BI** – to explore data, filter spatial relationships, and add boundaries.  
- **Excel** – to clean, structure, and geocode datasets before visualization.  

## Prerequisites
- A work or school Microsoft account with access to **Power BI**. Personal accounts are not accepted.  
- A dataset containing geographic coordinates (latitude and longitude) or location names.  
- Basic familiarity with spreadsheets and map-based visualizations.  

## Hands-On Build

### Step 1 – Prepare the Dataset in Excel  
**What:** Create a spreadsheet with columns for `Name`, `Latitude`, `Longitude`, and `Category`.  
**Why:** Clean, structured data ensures accurate spatial plotting and categorization.  
**Validate:** Verify that latitude and longitude values are numeric and correctly formatted.

### Step 2 – Import the Dataset into Power BI  
**What:** Open **Power BI Desktop**, select **Get Data → Excel Workbook**, and import your dataset.  
**Why:** Power BI connects your spreadsheet to visualization tools for mapping and analysis.  
**Validate:** The dataset appears in the *Fields* panel with all columns recognized.

### Step 3 – Add a Map Visualization  
**What:** Select the **Azure Maps** visual in the *Visualizations* pane to add it to your report.  
**Why:** Azure Maps is replacing the older map visuals in Power BI.  
**Validate:** An empty map appears on your report. You add the points in the next step.

### Step 4 – Configure Data Fields  
**What:** Assign `Latitude` and `Longitude` to their respective fields and drag `Category` to **Legend** for color coding.  
**Why:** Assigning fields correctly ensures accurate plotting and interpretability.  
**Validate:** Points appear color-coded by category and correspond to real-world locations.

### Step 5 – Filter and Interact with Data  
**What:** Add slicers or filters (e.g., by Category or Region) to explore data subsets.  
**Why:** Filters allow you to focus on specific patterns, populations, or timeframes.  
**Validate:** The map dynamically updates as you adjust filters.

### Step 6 – Add Boundaries with a Reference Layer  
**What:** Select the map, open the **Format** pane, and expand **Reference layer**. Choose **File Upload**, then **Browse**, and select a GeoJSON file or shapefile of relevant boundaries (e.g., districts, regions).  
**Why:** Boundaries give your points context and help ground them in real places.  
**Validate:** The boundaries appear on the map with your points.

### Step 7 – Analyze Spatial Relationships  
**What:** In the **Format** pane, turn on **Heat map** to show where points cluster. To compare whole regions, use **Filled map**, which needs a column of place names.  
**Why:** Spatial analysis highlights concentration areas and relationships between variables.  
**Validate:** Heatmap gradients or filled regions accurately reflect underlying data patterns.

### Step 8 – Apply Accessible and Ethical Design  
**What:** Adjust map colors, symbols, and legends for clarity and accessibility. Avoid cultural or political misrepresentation of borders.  
**Why:** Ethical visualization prevents bias and supports inclusive interpretation.  
**Validate:** The map passes color-contrast checks and reflects accurate, context-sensitive boundaries.

### Step 9 – Reflect on Spatial Bias and Representation  
**What:** Write a reflection discussing what patterns were revealed and how visualization choices affected interpretation.  
**Why:** Reflection helps surface hidden assumptions and improve responsible spatial storytelling.  
**Validate:** Save your reflection to `/deliverables/REFLECTION.md` including examples of spatial bias or ethical concerns.

## Responsible AI Checklist
| Principle | Spatial Question |
|------------|------------------|
| **Bias** | Does the map emphasize or exclude specific regions or groups? |
| **Consent** | Were geographic data sources gathered and shared ethically? |
| **Provenance** | Can you trace the origin and accuracy of map layers? |
| **Accessibility** | Are visual choices inclusive for all audiences (color, labels, scale)? |
| **Contextual Risk** | Could visualized data reveal sensitive or personal locations? |

## Validate & Troubleshoot
- **Points not displaying?** Check that coordinates are numeric and fields are correctly assigned.  
- **Map loads slowly?** Simplify data or reduce the number of visible layers.  
- **Incorrect boundaries?** Verify coordinate reference systems or update shapefile metadata.  
- **Accessibility issues?** Test with high-contrast mode and adjust color themes as needed.  

## Deliverable Checklist
- [ ] Structured and validated dataset in Excel.  
- [ ] Map visualization created in Power BI.  
- [ ] Boundaries added with a reference layer.  
- [ ] Ethical and accessible design applied.  
- [ ] Reflection completed in `/deliverables/REFLECTION.md`.  

© 2025 Ethan Watrall. Licensed under the MIT License.
