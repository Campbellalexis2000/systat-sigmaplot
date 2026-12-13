<h1 align="center">Systat Sigmaplot - Scientific Graphing and Statistical Analysis on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-8957e5?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><i>Systat Sigmaplot - curve fitting software, scientific graphing tool, statistical analysis app, Sigmaplot license</i></p>

<p align="center"><img src="./assets/cover.png" alt="Systat Sigmaplot on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🔧 Get Started on Windows</h2>

<p align="center">
  <a href="https://campbellalexis2000.github.io/systat-sigmaplot/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Systat Sigmaplot

Systat Sigmaplot is a scientific graphing and statistical analysis application developed by Systat Software Inc. It is used in academic, government, and industrial research settings to plot data, fit curves, and run statistical tests from a Windows desktop environment.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | 1.5 GHz dual-core | 2.5 GHz quad-core or higher |
| RAM | 4 GB | 16 GB |
| GPU or network | 1024x768 display | 1920x1080 display |
| Storage | 1 GB free disk space | 5 GB free disk space |
| Data import | Excel 2007+ workbook, CSV, ASCII text | Same plus ODBC-linked database sources |

## Recipes

### Recipe 1: Import an Excel sheet and assign plot variables
​
Load a worksheet from Excel and set up a first graph without retyping data.

1. Go to **File > Open** and select your `.xlsx` workbook.
2. In the Worksheet tab, confirm each column type (X, Y, Y error, label) by clicking the column header.
3. Click **Graph > Create Graph**, choose XY Line from the gallery, and map the assigned columns.
4. Preview the plot, then click **OK** to place it in the page.

**Gotcha:** Columns with date text can import as text, so set the column type to Numeric or Date before graphing.

### Recipe 2: Fit an exponential curve to measurements

Attach a nonlinear fit and export the equation and R squared value.

1. With the data sheet active, click **Analysis > Regression > Nonlinear Regression**.
2. Pick the Exponential Rise to Maximum equation from the built-in library.
3. Set initial parameter values in the Initial Parameters dialog and run the fit.
4. Copy the fitted parameters and r square into the report sheet.

**Gotcha:** Poor initial parameter guesses cause the solver to fail; seed values should match the data scale.

### Recipe 3: Add error bars and format axes for a publication figure

Turn a plain XY plot into a journal-ready figure with error bars and custom ticks.

1. Double-click a data point and open the **Error Bars** tab.
2. Select the error column and set cap width and bar style.
3. Double-click each axis, open **Range**, and enter tick intervals and axis labels.
4. Right-click the graph, choose **Graph Properties**, and set the export size.

**Gotcha:** Error bar columns must be adjacent to their Y column, or the series selector will not list them.

### Recipe 4: Run a two-sample t-test and report results

Compare two groups and write the outcome to a report page.

1. Open **Statistics > Hypothesis Testing > t-Test**.
2. Select the two sample columns and choose paired or independent as appropriate.
3. Set alpha and the alternative hypothesis in the dialog.
4. Send the output to a new report page for later editing.

**Gotcha:** Missing values in either group drop the whole row by default; check the Missing Data handling options first.

### Recipe 5: Build a multi-panel figure with two graphs on one page

Combine a scatter plot and a bar chart in a single figure.

1. Create each graph separately in its own page.
2. Go to **File > Page Layout** or use **Graph > Arrange Graphs** to open the layout wizard.
3. Set rows and columns, select the graphs to embed, and click **OK**.
4. Resize panels by dragging the frame edges in the page view.

**Gotcha:** Rescaling the page can shift legend positions, so lock legends before layout changes.

### Recipe 6: Export a vector figure for journal submission

Produce an EPS or PDF file with embedded fonts and no rasterized text.

1. With the graph page active, click **File > Export**.
2. Set the format to EPS or PDF and pick the target folder.
3. In the Export Options dialog, enable font embedding and maintain vector output.
4. Open the exported file to verify text is still selectable.

**Gotcha:** Raster elements such as inserted bitmap images stay rasterized even when the rest is vector.

## FAQ
​
### How do I switch Sigmaplot's import filter for text files with irregular delimiters?
Use **File > Open**, then open the Delimited Text options. Set the delimiter explicitly and uncheck any automatic quote handling that misreads your file.

### Why does a nonlinear fit report "singular matrix" when my equation looks fine?
The model is over-parameterized for the current data or the initial guesses are far off. Reduce free parameters or reset seeds near the expected values.

### Can Sigmaplot open a prior version's JNB notebook without conversion?
Older `.jnb` notebooks open through **File > Open** and convert on save. Save a copy first because the conversion writes a new file format.

### Where do I change the default graph template used by every new plot?
Edit the template in **Graphs > Template Manager**, pick the XY category, and set your preferred style as the default before creating new graphs.

## Notes

Systat, Sigmaplot, and the Sigmaplot logo are trademarks of Systat Software Inc. Windows is a trademark of Microsoft Corporation. This page describes the Windows desktop edition and is not affiliated with the vendor.

<!-- m:cf386bccec -->
