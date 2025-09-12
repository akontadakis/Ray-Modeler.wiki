# Features Roadmap

## Parametric Study & Optimization Module
This feature would transform the application from a single-scenario analysis tool into a powerful design exploration engine. Instead of manually changing one variable at a time, users could define a range of inputs and have the application automatically run simulations for all combinations.

**Why it's useful:** It automates the tedious process of exploring design options, helping users find optimal solutions for competing goals (e.g., maximizing daylight while minimizing glare) much faster.

**Key Components:**
* **Variable Selection UI:** Allow the user to select multiple parameters (e.g., Room Orientation, WWR, Overhang Depth, Glazing Transmittance) as variables.
* **Range & Step Definition:** For each selected variable, the user would define a minimum value, a maximum value, and a step interval (e.g., WWR from 20% to 60% in steps of 10%).
* **Simulation Recipe Link:** The user would link the parametric study to a specific simulation recipe (like "Annual Daylight" or "Imageless Annual Glare").
* **Automated Execution (Electron):** The application would generate a master script that iterates through all variable combinations, creates a unique results folder for each run, and executes the simulation.
* **Results Browser & Visualizer:** A new UI panel would display the results of all runs in a table or parallel coordinates plot. Clicking a result would load its corresponding data into the 3D analysis view for direct comparison.

## Context & Site Modeling
Currently, the model exists in a vacuum. Adding the ability to model the surrounding site context would drastically improve the accuracy of daylight and shadow analysis, as exterior obstructions are a primary factor.

**Why it's useful:** Simulations would reflect real-world conditions more accurately, leading to better design decisions regarding building form, orientation, and facade design.

**Key Components:**
* **Simple Massing Tools:** Provide basic tools within the app to draw, extrude, and place simple block buildings or obstructions around the primary model.
* **Topography Import:** Allow users to import a simple heightmap or contour lines to generate a ground plane with topography.
* **Context from OpenStreetMaps:** Integrate with an API like OpenStreetMaps to automatically pull building footprint and height data for a given location, generating a basic urban context with a single click.
* **Material Assignment:** Allow users to assign a simple, generic reflectance value to all context buildings (e.g., 0.2 or 0.3).
* **Simulation Integration:** The generated context geometry would be automatically included as part of the scene in all Radiance simulations.

## Interior Furniture & Partitions Library
Simulations in an empty room can overestimate daylight levels at the work plane. Adding interior elements provides a more realistic assessment of light distribution.

**Why it's useful:** It accounts for light obstruction and reflection from furniture and partitions, giving a more accurate picture of illuminance on task surfaces.

**Key Components:**
* **Pre-built Asset Library:** A sidebar containing simple, low-polygon 3D models of common office/room furniture (desks, chairs, shelves, simple partitions).
* **Drag-and-Drop Placement:** Users could drag assets from the library directly into the 3D scene.
* **Simple Manipulation:** Once in the scene, objects could be moved, rotated, and scaled using a 3D gizmo (similar to the viewpoint gizmo).
* **Material Customization:** Allow users to assign a basic material (e.g., "Wood_Dark", "Metal_Chrome", "Fabric_Light") to these assets from a predefined palette.
* **Scene Integration:** These objects would be saved with the project and included in the Radiance geometry files for simulation.

## Automated Report Generator
While the app has excellent interactive dashboards, a professional workflow requires a way to export findings into a shareable, static format for clients, colleagues, or compliance documentation.

**Why it's useful:** Bridges the gap between interactive analysis and professional deliverables, making the tool's output directly usable in reports and presentations.

**Key Components:**
* **Template-Based Layout:** Create predefined report templates (e.g., "Annual Daylight Report," "Glare Compliance Report").
* **Content Selection:** Allow the user to select which results to include in the report (e.g., sDA/ASE dashboard, temporal map for a specific sensor, glare rose, 3D false-color renderings).
* **Project Information:** Automatically pull project details (name, location, dimensions, material settings) from the UI panels.
* **Image Capture:** A function to capture high-resolution screenshots of the current 3D viewport or specific charts.
* **Export to PDF/HTML:** The final step would be to compile all selected information and images into a clean, well-formatted PDF or standalone HTML file that can be easily shared.

## Geometry Importer for Complex Models
This feature would allow users to import geometry from common architectural modeling software, breaking free from the single parametric box and enabling analysis of more complex, real-world designs.

**Why it's useful:** Architects and designers rarely model in simple boxes. This would allow them to analyze their actual design files from programs like Rhino, SketchUp, or Revit, making the tool applicable to a much wider range of projects.

**Key Components:**
* **File Parser:** Implement support for common 3D formats like `.obj` (with `.mtl` for materials), `.gltf`, or industry-specific formats like gbXML (for building geometry and zones).
* **Surface Identification UI:** After import, provide an interface where the user can click on surfaces (or select them by material name) and tag them as "Floor," "Wall," "Ceiling," or "Glazing." This is crucial for applying the correct materials and sensor grids.
* **Automatic Scaling & Centering:** Include options to automatically scale the imported model to the correct units (meters) and center it in the scene.
* **Radiance Conversion:** The importer would need to convert the mesh geometry into the Radiance polygon format for simulation.

## LEED v4.1 Daylight Credit Automation
This would be a specialized compliance recipe that automates the specific calculations and thresholds required for achieving LEED (Leadership in Energy and Environmental Design) daylight credits (EQc7).

**Why it's useful:** LEED certification is a major driver in the architecture and engineering industry. A dedicated, one-click workflow would be an incredibly valuable feature for professionals aiming to document and achieve these credits.

**Key Components:**
* **Dedicated Recipe:** A new "LEED v4.1 Daylight" recipe in the Simulation Sidebar.
* **Automatic Thresholds:** The recipe would be pre-configured to use the correct simulation parameters, illuminance thresholds (300 lux, 1000 lux), and analysis hours (8 am - 6 pm) as specified by LEED.
* **sDA and ASE Calculation:** It would leverage the existing sDA/ASE engine but apply LEED's specific pass/fail criteria (e.g., `$sDA_{300/50\%} \ge 55\%$, $ASE_{1000/250} < 10\%$`).
* **Compliance Report:** Generate a summary report table clearly showing the project's floor area, regularly occupied area, calculated sDA and ASE values, and the number of LEED points achieved (1-3). This could be part of the automated report generator feature.

## Custom Material & BSDF Library Manager
This feature would allow users to save, manage, and reuse their own library of custom-defined materials and complex glazing systems.

**Why it's useful:** Lighting designers often work with a specific palette of materials or certified glazing products. This would save significant time by eliminating the need to re-define materials or re-upload BSDF files for every new project.

**Key Components:**
* **Library Panel:** A new UI panel where users can view saved materials. Each entry would show a preview sphere, the material name, and its properties.
* **Save to Library:** In the "Material Properties" panel, add a "Save to Library" button that captures the current settings for a surface type.
* **Apply from Library:** Users could then drag-and-drop a saved material from the library onto a surface in the 3D view to apply it instantly.
* **BSDF Management:** The library would also manage uploaded BSDF `.xml` files, allowing users to assign custom names (e.g., "Triple-Pane Low-E") and preview their properties without having to find the file each time.

## Visual Query for AI Assistant (Multimodal Analysis)
This feature would upgrade the existing AI Assistant with multimodal capabilities, allowing it to "see" and interpret visual data from renderings or charts.

**Why it's useful:** It creates a highly intuitive and powerful way for users to debug their simulations and understand results. Instead of trying to describe a problem, they can simply show it to the AI.

**Key Components:**
* **Screenshot Upload:** Add a button in the AI chat panel to upload an image (e.g., a screenshot of a rendering with a glare problem, or a chart from the analysis panel).
* **Multimodal AI Integration:** Use a vision-capable AI model (like Gemini) to process both the user's text prompt and the uploaded image.
* **Contextual Analysis:** The AI would analyze the image in the context of the current scene parameters. For example, a user could upload a rendering and ask, *"Why is this area so dark?"* The AI could analyze the image, identify the dark corner, and then check the scene data to determine if it's due to an overhang, low surface reflectance, or lack of electric lights in that area.
* **Interactive Response:** The AI could respond by not only explaining the issue but also suggesting an action, such as *"The wall reflectance is only 0.2. Would you like me to increase it to 0.5?"*


# Implemented

## Lighting Energy & Cost Estimator
This feature would extend the electric lighting design capabilities to include energy consumption and operational cost analysis, providing a more holistic view of the lighting strategy.

**Why it's useful:** It directly connects lighting design decisions to tangible outcomes like energy usage and cost, which are critical metrics for building owners and for achieving sustainability goals.

**Key Components:**
* **Lighting Power Density (LPD):** In the Artificial Lighting panel, add an input for the wattage of each luminaire. The app would automatically calculate the LPD (W/m²) for the space.
* **Energy Calculation:** When running an annual simulation with daylighting controls enabled, the generated post-processing script would also calculate the total annual energy consumption (kWh/year) by factoring in the hours the lights are on and their dimming levels.
* **Cost Input:** In the Project Setup panel, add a field for the local electricity cost (e.g., $/kWh).
* **Results Dashboard:** Add a new section to the Analysis Dashboard to display the results:
    * Calculated LPD (W/m²).
    * Annual Lighting Energy Use (kWh/yr).
    * Annual Lighting Operating Cost ($/yr).
    * A comparison showing energy saved due to daylighting controls.
