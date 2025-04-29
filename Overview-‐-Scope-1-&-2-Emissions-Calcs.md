# Scope 1 & 2 Emissions Calcs Introduction
Visual data flow tools (eg KNIME, Dataiku, Alteryx, Apache Hop) have good compatibility with emissions calculations for several reasons including
* Easy connectivity to internal and external data sources
* Clear calculation traceability
* All in one interface where lots of calculations can be stored in one place (de-siloed)
* Blend of automation and manual control is well suited to high quality and complex calculations

This overview page lists give general tips and guidance for how to sequence data operations to get the most from your emissions data in visual data flows.

# General wiki guidance
* Please avoid using tables and use headers & sub-headers for nesting information.  This is to maximise speed of general users being able to contribute to wiki pages using the generic markdown formatting header shown in Git

# Scope 1 & 2 Emissions Calcs General Guidance
The following are some top tips for performing base emissions calcs in visual data flow tools.  Tips are presented in the following format: 
1. **Suggested Tip**
  * Why?
  * Alternative Approaches


1. **Keep primary consumption data in fine resolution, such as on hourly basis**, and don't aggregate/average them until the end of your calculations
* This allows for generating rich & trendable energy, corrected plant measurement and carbon data that are an excellent foundation for other business line analysis.  For example accurate hourly energy calculations could be used by operations, financial analysts, data scientists and ESG teams are easily published from visual data flow tools.  This is particularly important for use of emissions data in Product Carbon Footprint (PCF) calculations which require splitting emissions data based on production intervals not regular time intervals.
* Alternative approaches, which perhaps work for simpler, less production focused organisations is to aggregate all inputs ahead of calculations to the same time period (eg monthly, quarterly or annual data).  This typically leads to more pre-processing of data which means data flows are simpler but produce less granular data for export.

2. **Arrange input data tables by time interval and maybe also function**.  For instance all time series data needed for calculations, which are the same time interval, are best to stay together in the same table.  Manual data overrides that have manually entered time intervals can stay together in the same table and any constants, such as emissions factors, can stay together in the same table.  Some of these tables could be split by function but usually there is a way to combine them.
* The strengths of visual data flow tools links to the way they can handle many tables of data moving through flows in series or parallel.  They are not as good as excel/google sheets at vlookups/hlookups across tables.  Therefor if the data is not arranged together it is more cumbersome, needing more steps, to performance calculations & operations.  The flip-side limitation to combining all data into one table is that rows are typically determined by the time series data intervals in Scope 1 & 2 calculations.  It get's messy when trying to load all data into one table upfront.
* A potential alternative to this suggested approach is to break the data flow into sections and introduce new data (tables) as new operations take place.  This can be good for making it clear what data operations are taking place, however the downside is a more cluttered visual data flow.

3. **Try to combine engineering calculations into as few nodes / widgets as possible**.  Typical engineering calculations for Scope 1 & 2 emissions include Units of Measure (UOM) conversion, fuel characteristics calculations (eg density, emissions factors), flow meter corrections from assumed conditions and emissions calculations.
* Keeping the important, auditable calculations together speeds up internal and external audit checks and makes the traceability of the data flows very concise.  In Knime and Dataiku there are now calculation functions that allow for sequential math & string operations to be done in one node (**in Knime this is the 'Expression' node**), which means many columns or sheets in an excel file can be combined into one small node.  This is powerful for simplifying a visual data flow appearance, leaving more visual space for more complex or parallel analysis.
* It probably doesn't make sense to pile all calculations into one node as then the scrolling and navigation inside that node can be cumbersome.....so some level of partitioning calculations nodes by similarity could make sense. 

4. **Document lots of comments in calculation nodes**
* This allows for simplifying or event eliminating additional documentation needed for the Scope 1&2 calculation work process.  The following image and copied text gives an example of leaving calculation background in a particular calculation box.
* Alternative approach could be to leave a link in the calculation boxes out to a central documentation library in your organisation which is similarly elegant and probably more work.
Example calculation text from Knime calculation box where # precedes a comment:
> # Plant fuel density based on normalised mol composition
> # Densities from eng toolbox (mixture of NTP/STP but used as demo) https://www.engineeringtoolbox.com/gas-density-d_158.html
> # (MW; kg/m3) C1 (16.043;0.717) C2 (30.07 / 1.264) C3 (44.09 / 1.882) C4 (58.1/2.5) H2 (2.016 / 0.0899)
> # Normally would include normalisation of compositions however data is already normalised
> $["xi83001_plant_fuel_C1 [frac mol]"]*0.717+$["xi83002_plant_fuel_C2 [frac mol]"]*1.264+$["xi83003_plant_fuel_C3 [frac mol]"]*1.882+$["xi83004_plant_fuel_C4 [frac mol]"]*2.5+$["xi83006_plant_fuel_h2 [frac mol]"]*.0899'

![image](https://github.com/user-attachments/assets/5040b461-88ba-472d-a0fd-28094de5fd94)

