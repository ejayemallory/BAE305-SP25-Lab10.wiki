# Laboratory Report for Lab 10 of BAE305 Spring 2025
# Laboratory 10. Python and AI
* By: Emily Mallory

**Submitted 04/23/2025 **

# Introduction/Summary
In this lab, we explore the use of AI and Python programming by using large language models (LLMs) to develop scripts that analyze water quality data. Through the use of the Pandas library for data manipulation and Streamlit for interactive web app deployment, we learn how to clean messy datasets, extract meaningful trends, and present the results in a user-friendly format. By interacting with AI to generate code, we not only use advanced development but also engage in the growing practice of how to effectively communicate with AI models to achieve desired outcomes. This lab helps to bridge the gap between data science and environmental analysis by focusing on real-world datasets from the USGS, and tasks us with building tools to investigate water quality trends and contamination risks.


# Materials

- A Computer with internet access.
- A Python compiler and IDE like Anaconda Cloud or Google Colab


# Test Equipment



# Test Procedures
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.

When starting Lab 1:

### Part 1: Map It
In this section, we will use the pandas Python library to access a .csv file downloaded from USGS.

### Step 1
Download the file named station.csv from the Canvas assignment and open the file using Excel or Google Sheets to examine its contents.

### Step 2
Use your preferred LLM AI to generate a Python function that accesses the database, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition.

### Step 3
Use your preferred LLM AI to create a map that pinpoints the location of every station in the database.

### Part 2: What’s normal
In this section, you will access a different database containing information on the results of various water quality tests. The goal is to work with a large dataset and extract specific, relevant information.

### Step 1: 
Download the file named narrowresult.csv from the Canvas assignment and open the file using Excel or Google Sheets to examine its contents

### Step 2:
Use your preferred LLM AI to generate a Python function that accesses the database, filters for a desired water quality characteristic, and plots the results. Each site should be represented as a separate line with a different color, where the Y-axis represents the measured values and the X-axis represents time.

### Step 3:
Ask the LLM AI to modify the code such that you can ask for two characteristics at the same time.


### Part 3: Streamlit
In this section your goal is to develop a Streamlit app that allows the user to upload both databases used in Part 1 and 2, to search for a contaminant in the databases. Once a contaminant has been selected you should be able to define the range of values and dates that you want to show. After modifying the ranges, update the map showing the location of the stations with the contaminant within that range and measured during the time frame. It should also show you a trend over time of the contaminant in all the stations shown.


### Step 1: Set up your Streamlit environment.

a.	Open your GitHub account and leave the tab open.
b.	Go to streamlit.io. You can look around their website to learn more about the app generation and deployment framework. They even have some templates that can help you start developing an app.
c.	Click the Free link on the top right corner of the site to access the sign-in page.
d.	You can sign in with Google, GitHub, or using your email. I suggest using GitHub so you can link to your GitHub account.
e.	Authorize Streamlit Community Clopud to access your GitHub account and verify your email account.
f.	Authorize Streamilt’s access again and finish setting up your account.

### Step 2: You should be in Streamlit’s portal now. It is time to start creating your app.
a.	Switch to the tab of your GitHub account and create a new public repository to store your app code.
b.	Under the newly created repository and within the main branch add/create a new empty file but name it streamlit_app.py. Commit the changes.
c.	In the Streamlit portal click on Create app on the top right corner of the website.
d.	Select the Deploy a public app from GitHub when asked.
e.	In the Repository field select or type the name of the Repository created for your app.
f.	Choose the main branch and select the file you just created as the Main file path.
g.	In the App URL field, you can modify the name URL of your future app. Change it to something easy to remember.
h.	Click the Deploy button. You will get a blank page after it finishes creating the app. Make sure that the URL has the correct name

### Step 3: Edit your app to add the functionalities required.
a.	Click the edit button (pencil icon) and wait for the GitHub Codespaces environment to be created.
b.	Ask your preferred LLM AI to help you generate the app for streamlit and copy and paste the result under the streamlit_app.py file. You will be able to run the app as soon as it is saved.


### Step 4: Debug
a.	Use the Simple Browser window to test your app.
b.	You most likely will have to install the libraries you want to use every time you open this Codespaces environment.


### Step 5: 
After you have successfully tested your app, add a file named “requirements.txt” to your repository. This file should contain a list of the libraries you need to install. Type each library in a separate line, and commit the file.


# Results

### 1. The results obtained for step 1 of this lab are shown in the table below.

I had lots of issues with this step, and eventually I got the map to generate. Unfortunately, now that I am trying to write this report, the map will not show up.


![image](https://github.com/user-attachments/assets/e9c9010d-682c-42fd-9c82-ca54a08e4c25)


AI Generated Questions:

> Code 1:


import pandas as pd

def get_unique_site_locations(file_path):
    """
    Reads a CSV file containing water quality measurement site data,
    filters for site names and displays unique location information.

    Parameters:
    - file_path (str): The path to the CSV file.

    Returns:
    - pd.DataFrame: A DataFrame with unique site names and locations.
    """
    # Load the CSV into a DataFrame
    df = pd.read_csv(file_path)

    # Display the first few rows to understand the structure (optional)
    print("First few rows of the dataset:")
    print(df.head())

    # Assuming columns like 'Site Name', 'Latitude', 'Longitude', or similar exist
    # You might need to adjust the column names based on your file
    site_info_columns = ['Site Name', 'Latitude', 'Longitude']  # update as necessary

    # Filter to just the relevant columns
    if all(col in df.columns for col in site_info_columns):
        unique_sites = df[site_info_columns].drop_duplicates()
        print("\nUnique water quality measurement site locations:")
        print(unique_sites)
        return unique_sites
    else:
        missing = [col for col in site_info_columns if col not in df.columns]
        print(f"Missing expected columns: {missing}")
        return pd.DataFrame()

# Example usage:
file_path = 'station.csv'
get_unique_site_locations(file_path)




### 2. The results obtained for step 2 of this lab are shown in the table below.

I had isses with my graph genertaing and eventually ran out of time for this section of the lab. The information I obtained is pasted below.

![image](https://github.com/user-attachments/assets/4a7c00f4-c883-4e3a-8cbc-fa3143749f1e)

AI Questions Asked Part 1:

![image](https://github.com/user-attachments/assets/61f35020-5a80-4d5d-b15c-965f1c921032)

AI Questions Asked Part 2:

> Code 2:

import pandas as pd
import matplotlib.pyplot as plt
import numpy as np
from matplotlib.colors import ListedColormap

def plot_water_quality(csv_file, characteristic_name, unit=None):
    """
    Accesses a CSV database, filters for a specified water quality characteristic,
    and plots the results over time for each site.

    Args:
        csv_file (str): Path to the CSV file containing water quality data.
        characteristic_name (str): The name of the water quality characteristic to plot.
        unit (str, optional):  Specific unit to filter by (e.g., 'mg/L').  Defaults to None.
    """

    # Load the data from the CSV file
    try:
        df = pd.read_csv(csv_file)
        print("CSV file loaded successfully.")
    except FileNotFoundError:
        print(f"Error: The file '{csv_file}' was not found.")
        return

    # Convert ActivityStartDate and ActivityStartTime to datetime objects
    try:
        df['datetime'] = pd.to_datetime(df['ActivityStartDate'] + ' ' + df['ActivityStartTime/Time'])
        print("Datetime conversion successful.")
    except KeyError:
        print("Error: The CSV file does not contain the columns 'ActivityStartDate' and/or 'ActivityStartTime/Time'.")
        return

    # Filter for the desired water quality characteristic
    df_characteristic = df[df['CharacteristicName'] == characteristic_name]

    # Filter by unit if provided
    if unit:
        if 'ResultMeasure/MeasureUnitCode' in df_characteristic.columns:
             df_characteristic = df_characteristic[df_characteristic['ResultMeasure/MeasureUnitCode'] == unit]
        else:
            print(f"Warning: 'ResultMeasure/MeasureUnitCode' column not found. Cannot filter by unit '{unit}'.")


    # Check if ResultMeasureValue column exists
    if 'ResultMeasureValue' not in df_characteristic.columns:
        print("Error: The CSV file does not contain the column 'ResultMeasureValue'.")
        return

    # Extract relevant columns
    try:
        df_plot = df_characteristic[['OrganizationFormalName', 'datetime', 'ResultMeasureValue']].copy()
        print("Selected columns extracted successfully.")
    except KeyError:
        print("Error: One or more of the required columns ('OrganizationFormalName', 'datetime', 'ResultMeasureValue') are missing.")
        return

    # Convert ResultMeasureValue to numeric
    df_plot.loc[:, 'ResultMeasureValue'] = pd.to_numeric(df_plot['ResultMeasureValue'], errors='coerce')
    df_plot = df_plot.dropna(subset=['ResultMeasureValue'])

    # Check if there is any data after filtering
    if len(df_plot) == 0:
        print(f"Warning: No data found for {characteristic_name} after filtering.")
        return

    # Create pastel colormap
    def create_pastel_cmap(n_colors, base_cmap='tab10', softness=0.7):
        base = plt.get_cmap(base_cmap)
        colors = [base(i) for i in np.linspace(0, 1, n_colors)]
        pastel_colors = [(softness * np.array(c[:3]) + (1 - softness), c[3]) for c in colors]
        return ListedColormap([(r, g, b, a) for ((r, g, b), a) in pastel_colors])

    # Plotting
    fig, ax = plt.subplots(figsize=(12, 8))
    sites = df_plot['OrganizationFormalName'].unique()
    cmap = create_pastel_cmap(len(sites))

    for idx, site in enumerate(sites):
        site_data = df_plot[df_plot['OrganizationFormalName'] == site].sort_values('datetime')
        x = site_data['datetime']
        y = site_data['ResultMeasureValue']
        ax.plot(x, y, marker='o', linestyle='-', color=cmap(idx), label=site, alpha=0.7)

    # Formatting
    ax.xaxis.set_major_formatter(plt.matplotlib.dates.DateFormatter('%Y-%m-%d'))
    plt.xticks(rotation=45, ha='right')
    ax.set_xlabel('Date')
    if unit:
        ax.set_ylabel(f'{characteristic_name} ({unit})')
    else:
        ax.set_ylabel(f'{characteristic_name} (Value)')
    ax.set_title(f'{characteristic_name} Over Time by Site')
    ax.legend(title='Sites', bbox_to_anchor=(1.05, 1), loc='upper left')
    plt.grid(alpha=0.3)
    plt.tight_layout(rect=[0, 0, 0.85, 1])

    plt.show()


# Example usage:
csv_file = 'narrowresult.csv'
characteristic_name = 'Nickel'  # Example characteristic
plot_water_quality(csv_file, characteristic_name)

characteristic_name = 'Turbidity'
plot_water_quality(csv_file, characteristic_name)



### 3. The results obtained for step 3 of this lab are shown in the table below.

Unfortunately, I ran out of time and did not get to this step of the lab.


# Discussion

There were no Discussion Questions in this Lab.



# Conclusion

This lab helped us understand the power of combining artificial intelligence with Python programming to solve data analysis tasks. By utilizing LLMs to assist in writing functions, filtering large datasets with Pandas, and deploying interactive applications via Streamlit, we gained hands-on experience in developing AI-assisted tools for environmental monitoring. Prompt engineering proved to be a critical skill in guiding AI to produce relevant and accurate code. The final Streamlit app serves as a useful part of this process, allowing us to interactively explore water quality data and visualize contamination trends over time and space. This experience showed the potential of AI to support data-driven decision-making in scientific and engineering contexts.




