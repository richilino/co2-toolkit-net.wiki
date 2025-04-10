# Outline

* [Data Transfer Emissions](#data-transfer-emissions)
* [Power Emissions](#power-emissions)
* [Custom Zones](#custom-zones)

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

## Power Emissions

If you simply need to know the emissions of a certain amount of kWh, you can use the `KilowattHoursToEmission` method. The calculation will be based on the Zone set in the CO2 Calculator class. Using this method, you can calculate operational emissions in a more fine-grained way

```csharp
var co2Calculator = new CO2Calculator(zone: ZoneRepository.World2021);

var result = co2Calculator.KilowattHoursToEmission(1000);
```

## Custom Zones

If you want to experiment with the power mix to create a custom Zone, use the `ZoneFactory`. In this example, we create a Zone with a custom energy mix (50% Gas, 10% Coal and 40% Hydropower), which we can then reuse in the CO2 Calculator class.

```csharp
var zone = ZoneFactory.Create("TestZone")
                      .WithPowerSource(PowerSourceRepository.Gas, 0.5)
                      .WithPowerSource(PowerSourceRepository.Coal, 0.1)
                      .WithPowerSource(PowerSourceRepository.Hydropower, 0.4)
                      .Generate();
```