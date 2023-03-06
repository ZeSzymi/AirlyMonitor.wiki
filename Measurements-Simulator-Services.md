# Measurement Simulator Services

## MeasurementSimulatorService

This code defines a C# service class named MeasurementSimulatorService. This service generates and saves simulated measurements for a set of installations. The service has a constructor that takes four arguments:

IMeasurementGenerationService: A service that generates the simulated measurements.
IMeasurementRepository: A repository that persists the simulated measurements.
IInstallationsRepository: A repository that provides the installation IDs for which measurements should be generated.
ILogger<MeasurementSimulatorService>: A logger that logs information and errors for the service.
The SimulateAsync method is the main method of this service. This method takes a DateTime parameter that represents the current date and time. This method generates simulated measurements for a set of installations using the IMeasurementGenerationService service, persists the measurements using the IMeasurementRepository repository, and logs information about the process using the ILogger<MeasurementSimulatorService> logger.

```
  public async Task SimulateAsync(DateTime now)
        {
            try
            {
                var installationIds = (await _installationRepository.GetInstallationIdsAsync()).ToList();
                _logger.LogInformation($"Generating measurements for installations: {installationIdsToString(installationIds)}");

                var measurements = _measurementGenerationService.GenerateMeasurements(installationIds, now);
                _logger.LogInformation($"Generated measurements: {JsonConvert.SerializeObject(measurements)}");

                await _measurementRepository.AddMeasurementsAsync(measurements);
                _logger.LogInformation($"Measurements added to database succesfully");
            }
            catch (Exception e)
            {
                _logger.LogError(e, e.Message); 
            }
        }
```
## MeasurementsBackgroundService

This code defines an ExecuteAsync method that is part of a class that extends the BackgroundService class. The ExecuteAsync method is responsible for periodically generating and persisting simulated measurements for a set of installations. The method takes a CancellationToken parameter that can be used to signal cancellation of the method execution.

The ExecuteAsync method creates a PeriodicTimer object that represents a timer that triggers every 30 minutes. The while loop executes as long as the PeriodicTimer object signals that the next tick has occurred, and the CancellationToken has not been signaled.

Inside the while loop, the current UTC date and time is obtained, and a new scope is created using the _serviceScopeFactory field. This scope is used to resolve the IMeasurementSimulatorService service, which is responsible for generating and persisting simulated measurements.

```
        protected override async Task ExecuteAsync(CancellationToken stoppingToken)
        {
            var timer = new PeriodicTimer(TimeSpan.FromMinutes(30));
            while (await timer.WaitForNextTickAsync(stoppingToken))
            {
                var utcNow = DateTime.UtcNow;
                using (var scope = _serviceScopeFactory.CreateScope())
                {
                    var measurementSimulatorService = scope.ServiceProvider.GetRequiredService<IMeasurementSimulatorService>();
                    await measurementSimulatorService.SimulateAsync(utcNow);
                }
            }
        }
```

## MeasurementGenerationService

The method uses LINQ's Select extension method to create a new Measurement object for each installation ID in the input list. Each Measurement object has its InstallationId property set to the corresponding installation ID. The FromDateTime and TillDateTime properties are set to the values calculated earlier for the start and end of the hour.

For each Measurement object, a list of MeasurementValue objects is generated using methods that generate simulated values for various types of measurements, such as PM1, PM2.5, temperature, and humidity. Each MeasurementValue object is initialized with a simulated value for a specific type of measurement.

```
public List<Measurement> GenerateMeasurements(List<int> installationIds, DateTime utcNow)
        {
            var from = new DateTime(utcNow.Year, utcNow.Month, utcNow.Day, utcNow.Hour - 1, 0, 0);
            var till = new DateTime(utcNow.Year, utcNow.Month, utcNow.Day, utcNow.Hour, 0, 0);

            return installationIds.Select(id => new Measurement
            {
                InstallationId = id,
                FromDateTime = from,
                TillDateTime = till,
                MeasurementValues = new List<MeasurementValue>
                {
                    GeneratePM1(),
                    GeneratePM25(),
                    GeneratePM10(),
                    GeneratePressure(),
                    GenerateHumidity(),
                    GenerateTemperature(),
                    GenerateNO2(),
                    GenerateO3()
                }
            }).ToList();
        }
```