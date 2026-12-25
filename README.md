# Vehicle Fuel Consumption and CO2 Dashboard

**Which vehicles consume and emit the most.**

This project comes from the need to compare the fuel consumption and the emissions of vehicles without working through raw test records. Its main value is an interactive dashboard, open to anyone, that shows how brands, engines and fuels differ and how they have changed over time.

The project is a Power BI report on vehicles certified in Argentina. It covers 863 vehicle configurations from 52 brands, with certificates signed between October 2011 and August 2022. The project cleans the public test records in Power Query, models them as related tables and presents them in four interactive pages, to show how engine displacement, fuel type and brand relate to consumption and emissions. The dashboard and its [34-page report](docs/report.es.pdf) are in Spanish.

**Technologies:** Power BI, Power Query (M), DAX, Excel.

[Open the published dashboard](https://app.powerbi.com/view?r=eyJrIjoiY2YyMjY0ZTctMzFhYy00MmYzLTk0YjQtYzQ0MzcwYjZjMTNjIiwidCI6ImRmODY3OWNkLWE4MGUtNDVkOC05OWFjLWM4M2VkN2ZmOTVhMCJ9) (no account required; the link worked on 24 December 2026).

<p align="center">
  <img src="docs/images/dashboard_vehicle_dimensions.png" alt="Dashboard page with maximum consumption of 15.50 l/100 km, maximum emission of 382 g/km, average emission of 182.53 g/km, average consumption of 7.69 l/100 km, and rankings of five brands by highest consumption and lowest emissions" width="820">
</p>
<p align="center"><em>Vehicle dimensions page: consumption and emissions, filtered by engine displacement and fuel type.</em></p>

## Pages

| Page | Content |
|---|---|
| Portada | Cover with navigation |
| Dimensiones | Maximum and average values, five brands with the highest consumption and five with the lowest emissions; filters by displacement and fuel |
| Evolución | Average consumption and emissions by certificate year; filters by year and brand |
| Eficiencia | Scatter plot of consumption against emissions by brand and fuel, with a tooltip page |

## Findings

The figures below were calculated from the data stored in the `.pbix` file.

| Fuel | Vehicles | Mean combined consumption (l/100 km) | Mean CO2 (g/km) |
|---|---:|---:|---:|
| Petrol | 630 | 7.85 | 182.1 |
| Diesel | 153 | 7.72 | 203.0 |
| Hybrid | 80 | 6.34 | 146.5 |
| All | 863 | 7.69 | 182.5 |

- Consumption and CO2 are almost proportional (Pearson correlation 0.95). Displacement correlates less closely with consumption (0.71) and CO2 (0.70).
- There is no steady decrease over time. Mean CO2 was 180.8 g/km for certificates of 2017, 197.6 in 2020 and 170.3 in 2022.

<p align="center">
  <img src="docs/images/dashboard_brand_efficiency.png" alt="Scatter plot of average consumption against average CO2 emissions, one point per brand and fuel type; hybrids are concentrated at the lower left and RAM, Maserati and Ferrari at the upper right" width="820">
</p>
<p align="center"><em>Brand efficiency page: average CO2 in g/km (horizontal) and combined consumption in l/100 km (vertical).</em></p>

## Data and model

The source is the dataset "Ensayos de gases efecto invernadero y consumos" of the Argentine Ministry of Environment and Sustainable Development, published on [datos.gob.ar](https://www.datos.gob.ar/dataset). The source CSV and the Excel workbook used by the report are in a [public folder](https://drive.google.com/drive/folders/1NCbCmMAZwEPKfE1FYcOACoy1-KTDGEoW). The data were split in Excel into four tables that share a vehicle identifier.

| Table | Content |
|---|---|
| `Vehiculos`, `Consumos`, `Emision`, `Ensayos` | Vehicle attributes, consumption, CO2 and test records; one row per vehicle, one-to-one relationships |
| `Calendar` | Daily calendar created in DAX and related to the certificate date |
| `Marcas` | Averages for 85 combinations of brand and fuel, built in Power Query for the scatter plot |
| `Medidas` | Five DAX measures: average and maximum CO2; average, maximum and minimum consumption |

## Getting started

Use the published link, or open `sustainable-performance.pbix` in Power BI Desktop. The file contains the data, so the pages can be explored without other sources. A data refresh needs the workbook from the public folder above and a change of the file path in Power Query.

## Limitations

- On the Evolución page, the titles of the two cards are exchanged: "Maxima Emisión" shows consumption and "Consumo Maximo" shows CO2. The brand filter offers 12 of the 52 brands and opens with six of them selected; the selection must be cleared to see all vehicles.
- Missing values were replaced with constants in Power Query: 4 l/100 km for urban and extra-urban consumption, 1,499 cm³ for displacement and 19 April 2018 for the certificate date. This affects 5, 1 and 18 records; one urban consumption of 0 was also changed to 4.3. Combined consumption and CO2, the values used in the findings, have no gaps. Two vehicles keep an invalid displacement of 1 cm³ and were left out of the displacement correlations above.
- Early years have very few records: two vehicles in 2011, one in 2012 and two in 2013. The 2013 peak mentioned in the report depends on two vehicles.
- The averages describe certified configurations. They are not weighted by sales or by vehicles in use.
- The report cites 864 records. The source file has 863 plus a header row, so no record is missing.

## Authorship and licence

Final project by Alan Salazar for the Data Analytics course at Coderhouse, December 2022.

Released under the [MIT License](LICENSE). The licence does not cover the ministry's data, or the illustrations, icons and photographs in the dashboard and the report, whose origin is not recorded.
