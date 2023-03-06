# Services

## AlertsBackgroundService

This code represents a background service that runs periodically to evaluate alerts based on certain criteria. The code executes a loop that waits for a timer tick (one minute in this case) and then executes the EvaluateAlerts method.

```
 protected override async Task ExecuteAsync(CancellationToken stoppingToken)
        {
            var timer = new PeriodicTimer(TimeSpan.FromMinutes(1));
            while (await timer.WaitForNextTickAsync(stoppingToken))
            {
                var utcNow = DateTime.UtcNow;

                using (var scope = _serviceScopeFactory.CreateScope())
                {
                    var alertsMonitorService = scope.ServiceProvider.GetRequiredService<IAlertsMonitorService>();
                    await alertsMonitorService.EvaluateAlerts(utcNow);
                }   
            }
        }
```

## AlertsGeneratorService

This method generates alerts based on the given alert definitions, previous alerts, measurements, and current datetime. It loops through each alert definition and evaluates it against the corresponding installation's measurement. If the measurement meets the criteria for generating an alert, a new Alert object is created and added to the list of alerts to be returned.

The Alert object contains the datetime when the alert was generated, the ID of the alert definition that was evaluated, the ID of the installation for which the alert was generated, a list of AlertReport objects which contain the details of the alert rules that were met, an AQIAlertReport object which contains the details of the AQI alert rule that was met, and flags indicating whether the alert was previously raised and whether it should be raised now.

```
 private readonly IAlertsRepository _alertsRepository;
        private readonly ILogger<AlertsGeneratorService> _logger;

        public AlertsGeneratorService(
            IAlertsRepository alertsRepository, 
            ILogger<AlertsGeneratorService> logger)
        {
            _alertsRepository = alertsRepository;
            _logger = logger;
        }

        public async Task<List<Alert>> AddAlertsAsync(List<AlertDefinition> alertDefinitions, List<Alert> previousAlerts, List<Measurement> measurements, DateTime utcNow)
        {
            var alerts = new List<Alert>();

            foreach (var alertDefinition in alertDefinitions)
            {
                _logger.LogInformation($"Evaluating alertDefinition: {alertDefinition.Id} for installationId: {alertDefinition.InstallationId}");

                var measurement = measurements.FirstOrDefault(m => m.InstallationId == alertDefinition.InstallationId);
                if (measurement == null)
                {
                    continue;
                }

                var previousAlert = previousAlerts.FirstOrDefault(a => a.AlertDefinitionId == alertDefinition.Id);
                Alert alert;

                if (alertDefinition.AQIThreshold != null)
                {
                    var alertReport = alertDefinition.GetAQIAlertReport(measurement.AQI);

                    alert = new Alert
                    {
                        DateTime = utcNow,
                        AlertDefinitionId = alertDefinition.Id,
                        InstallationId = alertDefinition.InstallationId,
                        AlertReports = null,
                        AQIAlertReport = alertReport,
                        PreviousRaisedAlert = previousAlert?.RaiseAlert ?? false,
                        RaiseAlert = alertReport.RaiseAlert
                    };

                } else
                {
                    var alertReports = alertDefinition.AlertRules
                   .Select(alertRule => alertRule.GetAlertReport(measurement.MeasurementValues.FirstOrDefault(mv => mv.Name == alertRule.MeasurementName)))
                   .Where(a => a != null)
                   .ToList();

                    alert = new Alert
                    {
                        DateTime = utcNow,
                        AlertDefinitionId = alertDefinition.Id,
                        InstallationId = alertDefinition.InstallationId,
                        AlertReports = alertReports,
                        PreviousRaisedAlert = previousAlert?.RaiseAlert ?? false,
                        RaiseAlert = alertReports.Any(r => r.RaiseAlert)
                    };
                }

                _logger.LogInformation($"Alert report: {alert.Reports} | AQI alert report: {alert.AQIReport}");

                alerts.Add(alert);
            }

            return await _alertsRepository.AddAlertsAsync(alerts);
        }
```