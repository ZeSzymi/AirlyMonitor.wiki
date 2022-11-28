# Controllers

## AlertDefinitionsController 

Controller for managing alert definitions. Alert definitions are rules which alert monitor will use while checking measurements for given installation.

Controller is protected by app authorization

```
[Route("/api/[controller]")]

[Authorize]

public class AlertDefinitionsController : Controller
{
 ...
}
```

Action for adding alert definition.

```
[HttpPost()]
public async Task<IActionResult> AddAlertDefinition([FromBody] AlertDefinitionDto alertDefinition)
{
   var addedAlertDefinition = await _alertDefinitionsService.AddAlertDefinitionAsync(alertDefinition.ToAlertDefinition(User.Identity.Name));
   return Ok(addedAlertDefinition);
}
```
Action for getting alert definitions by installationId.

```
[HttpGet("{installationId}")]
public async Task<IActionResult> GetAlertDefinitions(int installationId)
{
    var alertDefinitions = await _alertDefinitionsService.GetAlertDefinitionsAsync(installationId);
    return Ok(alertDefinitions);
}
```
Action for getting all alarm definitions for user

```
[HttpGet("user")]
public async Task<IActionResult> GetAlertDefinitions()
{
    var alertDefinitions = await _alertDefinitionsService.GetAlertDefinitionsForUserAsync(User.Identity.Name);
    return Ok(alertDefinitions);
}
```

```
[HttpGet()]
public async Task<IActionResult> GetAllAlertDefinitions()
{
    var alertDefinitions = await _alertDefinitionsService.GetAlertDefinitionsAsync();
    return Ok(alertDefinitions);
}
```

## AlertsController

## InstallationsController

## MeasurementsController