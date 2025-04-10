# Outline

* [Data Transfer Emissions](#data-transfer-emissions)

## Data Transfer Emissions

The core functionality of this package is provided by the `CO2Calculator` class, which can be used to calculate the carbon emissions for data transfers.

```csharp
using CO2Toolkit;

// Calculation based on World Average Carbon Grid Emissions (2023)
var co2Calculator = new CO2Calculator();

// Example: Estimate emissions for 1 GB of data transfer
var bytesTransferred = 1_073_741_824;
var emissions = co2Calculator.BytesToEmission(bytesTransferred);

Console.WriteLine($"Estimated CO2e emissions: {emissions} grams");
```

By default, emissions are calculated using conservative / pessimistic assumptions. If you have more detailed information about your user base and infrastructure, calculations can be further adjusted by passing the following options:
- **greenHostingFactor [0-1]**: A value of 0 means 0% of your hosting provider's used power comes from renewable or zero-carbon sources. Conversely, a value of 1 means 100% of your hosting provider's used power comes from renewable or zero-carbon sources. *(Default: 0)*
- **newVisitorRatio [0-1]**: A value that represents the number of website visitors who have never visited your page. *(Default: 1)*
- **dataCacheRatio [0-1]**: The ratio of data that is cached for returning visitors. *(Default: 0)*

```csharp
var co2Calculator = new CO2Calculator(
    greenHostingFactor: 0.4, // 40% of power from renewables
    newVisitorRatio: 0.5, // 50% of users have never been on your site
    dataCacheRatio: 0.75 // 75% of content is cached for returning users
    );
```

If you need a more accurate calculation based on a certain geography, check if your desired region is available in the `ZoneRepository`. This will change the CO2 intensity for the _Operational Energy_ needed to transfer data.

```csharp
using CO2Toolkit;

// Calculation based on German Average Carbon Grid Emissions 
var co2Calculator = new CO2Calculator(zone: ZoneRepository.Germany);

// Example: Estimate emissions for 1 GB of data transfer
var bytesTransferred = 1_073_741_824;
var emissions = co2Calculator.BytesToEmission(bytesTransferred);

Console.WriteLine($"Estimated CO2e emissions: {emissions} grams (${ZoneRepository.Germany.Name}, ${ZoneRepository.Germany.Year})");
```