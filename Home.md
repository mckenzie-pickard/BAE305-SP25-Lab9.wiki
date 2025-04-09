Welcome to the BAE305-SP25-Lab9 wiki!
```
import pandas as pd
import folium

def load_and_filter_sites(file_path):
    df = pd.read_csv(file_path, dtype=str)  # Read everything as string first

    # Convert lat/lon to numeric (may contain missing or invalid data)
    df['LatitudeMeasure'] = pd.to_numeric(df['LatitudeMeasure'], errors='coerce')
    df['LongitudeMeasure'] = pd.to_numeric(df['LongitudeMeasure'], errors='coerce')

    # Filter for water quality monitoring sites (optional: depends on your use case)
    # For now, we'll just remove duplicates by location name + lat/lon
    unique_sites = df.drop_duplicates(subset=['MonitoringLocationName', 'LatitudeMeasure', 'LongitudeMeasure'])

    # Drop rows with missing coordinates
    unique_sites = unique_sites.dropna(subset=['LatitudeMeasure', 'LongitudeMeasure'])

    return unique_sites

def plot_sites_on_map(sites_df):
    # Make sure the dataframe isn't empty
    if sites_df.empty:
        raise ValueError("No valid monitoring sites to plot.")

    # Center the map around the mean location
    m = folium.Map(
        location=[sites_df['LatitudeMeasure'].mean(), sites_df['LongitudeMeasure'].mean()],
        zoom_start=6
    )

    # Add markers for each site
    for _, row in sites_df.iterrows():
        folium.Marker(
            location=[row['LatitudeMeasure'], row['LongitudeMeasure']],
            popup=row['MonitoringLocationName']
        ).add_to(m)

    return m

# Example usage:
file_path = "station.csv"  # Update this to match your file name if needed
sites = load_and_filter_sites(file_path)
map_display = plot_sites_on_map(sites)
map_display
```