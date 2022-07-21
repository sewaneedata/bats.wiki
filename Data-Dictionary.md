Data Variables:

Base Variables: 
* AUTO.ID: the species identified by the processing program Kaleidoscope 
* ALTERNATES: the alternative species ID(s) for AUTO.ID DATE: the date the bat call was recorded, in yyyy-mm-dd format 
* TIME: the time the bat call was recorded, in hh:mm:ss format 
* COMPARTMENT: the compartment the recording device was placed in SITE: the site within the compartment the recording device was placed in path: the file path the data was read from (for purposes of error tracing) Calculated variables: 
   * year: the year in which the call was recorded month: the named month in which the call was recorded 
   * monthN: the numeric month in which the call was recorded hour: the hour in which the call was recorded          
   * type: the environmental type of the compartment/site in which the call was recorded types: managed, unmanaged, or cove 

Data Folder Structure: Data folder Reference files Compartment folders Compartment_Site folders Fiscal Year folders Date Range folders Data file Summary file

Standard file path: Data/Compartment #/C#_S#/FY##/mm.dd.yy/filename.type

Reference files: 2018 Bat Acoustic Summary.xlsx An example excel document listing every bat call recorded in 2018, with tabs for the different sites, and the main bat activity summary tab. 2018 Filtered.csv An example combined and column filtered data set of bat calls from 2018, containing habitat type, site, DateTime, and species code wns_county_status.csv WNS Status determination of counties by state biologists, with year determined and year information was released. Note: Before 2017 exact dates were not recorded, only the winter season. January 1st was chosen to approximate this. The status season is the winter year for which the data was collected. Winter years roughly correspond to the period of November to May.

Folders: Compartment # The geographical compartment on Sewanee where the data was recorded C#_S# Compartment and Site ID where the recording device was placed FY## Fiscal Year in which the data was recorded Date Range The dates over which data was recorded