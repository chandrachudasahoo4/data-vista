# DataVista Dashboard

**Import a CSV, choose X and Y axis and it will auto visual in 4 different graphs.**

DataVista Dashboard is a simple data visualization tool built with Dash and Matplotlib. It allows users to quickly upload CSV files and generate insights through automated charts and summaries.

**Use Case:**
This tool is for users who need a fast way to visualize data from a CSV file. Instead of manual plotting, DataVista provides an instant dashboard with distribution, trends, performance, and scatter plots based on selected columns.

---

## Index
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Installation and Setup](#how-to-install)
- [How to Use](#how-to-use)
- [Requirements](#requirements)
- [License](#license)

---

## Tech Stack
- **Core Language:** Python 3.10+
- **Web Framework:** Dash (Plotly)
- **Data Manipulation:** Pandas
- **Visualization:** Matplotlib, Seaborn
- **Styling:** Vanilla CSS, Assets (Logo, Favicon)

---

## Features
- **CSV Import:** Easily upload any CSV file for instant processing.
- **Dataset Analysis:** View row counts, column counts, missing values, and duplicates.
- **Dynamic Selection:** Choose X and Y axes to customize visualizations.
- **Automated Charts:** Generates Pie, Line, Bar, and Scatter plots automatically.
- **Data Preview:** Quick view of the first few rows of your dataset.
- **Summary List:** Highlights top values based on selected categories.

<img src = "assets/screenshot.jpg">

---

## How to Install

1.  **Clone the Repository:**
    ```bash
    https://github.com/SubhamSathua/data-vista.git
    cd data-vista
    ```
2.  **Environment Setup:** Create and activate a virtual environment:
    ```bash
    python -m venv .venv
    .venv\Scripts\activate
    ```
3.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

---

## How to Use

1.  **Run the Application:**
    ```bash
    python app.py
    ```
2.  **Open Browser:** Navigate to http://127.0.0.1:8050.
3.  **Upload Data:** Click "Import CSV" and select your file.
4.  **Configure:** Use the dropdowns to select X-axis and Y-axis columns.
5.  **Visualize:** View the automatically updated graphs and summary.

---

## Requirements
- **OS:** Windows, macOS, or Linux.
- **Python:** Python 3.10 or higher.
- **Libraries:** Dash, Pandas, Matplotlib, Seaborn.

---

## License
This project is licensed under the [MIT License](LICENSE).

---
👤 Author
Chandrachuda Sahoo

GitHub: @chandrachudasahoo4
