# Collider Bias Simulation

## Overview

This project is a web-based, interactive simulation designed to explain and demonstrate the "collider bias." The application allows users to generate a dataset of two variables, visualize the data in a scatter plot, and then see how selecting a biased subsample (the "elite" group) can create a spurious correlation between the variables, even when they were originally uncorrelated.

## Features

### Core Simulation
- **Bivariate Data Generation:** Generates a dataset of two variables with a user-defined correlation.
- **Interactive Scatter Plot:** Visualizes the generated data points.
- **"Elite" Subgroup Selection:** Allows users to select a subsample of "elite" performers based on a percentile cutoff for both variables (an AND condition).
- **Statistical Analysis:** Displays key statistics for both the full sample and the "elite" subgroup, including:
    - Correlation
    - Mean
    - Standard Deviation
    - Minimum and Maximum values
- **Regression Lines:** Draws regression lines for both the full sample and the "elite" subgroup to visually represent the correlation.

### User Interface & Customization
- **Parameter Controls:**
    - Slider to control the initial correlation between the two variables.
    - Slider to control the percentile cutoff for the "elite" subgroup.
- **Customizable Labels:** Input fields to change the names of the X and Y axes and the names of the data groups.
- **"Regenerate Sample" Button:** Allows users to generate a new random sample while keeping the current parameters.
- **Responsive Design:** The application is designed to be responsive and usable on different screen sizes.

## Design and Style
- **Modern Aesthetics:** The application uses a clean and modern design with a focus on usability.
- **Color Palette:** A vibrant color palette is used to distinguish between the different data groups and to create a visually appealing interface.
- **Typography:** Clear and readable typography is used throughout the application.
- **Interactive Elements:** Interactive elements like sliders and buttons have a clear and consistent design.

## Current Plan
- **File:** `index.html`

### Steps
1. **Create the HTML structure:** Set up the main layout of the application, including the header, controls, chart area, and statistics display.
2. **Add CSS for styling:** Implement the modern design, including responsive layout, colors, and typography.
3. **Integrate Chart.js:** Include the Chart.js library from a CDN to create the scatter plot.
4. **Implement JavaScript logic:**
    - Write a function to generate bivariate normal data.
    - Write functions to calculate the required statistics (mean, std dev, correlation, min/max).
    - Implement the logic for filtering the "elite" subgroup.
    - Write the code to create and update the Chart.js scatter plot, including the regression lines.
    - Add event listeners to all user controls to make the application interactive.
5. **Add Explanations:** Include a brief explanation of the collider bias phenomenon.
6. **Final Polish:** Review and refine the code and design to ensure a high-quality user experience.
