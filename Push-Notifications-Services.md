# Services

## PushNotificationMessagesConsumer

The Consume method logs a message indicating that a message has been consumed for the user associated with the received PushNotificationMessage. It then attempts to send a push notification using the SendNotificationAsync method of the injected IFirebaseCloudMessageService object with the user ID, text, and detailed message from the received PushNotificationMessage object as input parameters. If an exception occurs during this operation, the exception is logged using the injected ILogger<PushNotificationMessagesConsumer> object.

The Consume method then attempts to send an email notification using the SendEmailAsync method of the injected IEmailNotificationService object with the entire received PushNotificationMessage object as an input parameter. If an exception occurs during this operation, the exception is logged using the injected ILogger<PushNotificationMessagesConsumer> object.

```
        public async Task Consume(ConsumeContext<PushNotificationMessage> context)
        {
            _logger.LogInformation($"consumed message for user: {context.Message.UserId}");
            try
            {
                await _firebaseCloudMessageService.SendNotificationAsync(context.Message.UserId, context.Message.Text, context.Message.DetailedMessage);
            } catch (Exception ex)
            {
                _logger.LogError(ex, ex.Message);
            }

            try
            {
                await _emailNotificationService.SendEmailAsync(context.Message);
            } catch (Exception ex) 
            {
                _logger.LogError(ex, ex.Message);
            }
        }
```

## FireBaseCloudMessagesService

First, the method retrieves the device token associated with the given user ID from a private field called _deviceTokens. If no token is found, the method returns without sending any notification.

If a token is found, the method creates a new Message object, which contains a Notification object with the title and body of the message. The body object is first serialized using JSON serialization provided by JsonConvert.SerializeObject method.

After creating the message object, the method sets the recipient token to the message and sends it using the FirebaseMessaging.DefaultInstance.SendAsync method. 

```
 public async Task SendNotificationAsync<T>(string userId, string title, T body)
        {
            var token = _deviceTokens.GetValueOrDefault(userId);

            if (token == null)
            {
                return;
            }

            var message = new Message()
            {
                Notification = new Notification()
                {
                    Title = title,
                    Body = JsonConvert.SerializeObject(body)
                },
                Token = token
            };

            try
            {
                var response = await FirebaseMessaging.DefaultInstance.SendAsync(message);
                _logger.LogInformation($"Message sent successfully: {response}");
            }
            catch (FirebaseMessagingException ex)
            {
                _logger.LogError($"Error sending message: {ex.Message}", ex);
            }
        }
```

## TokenValidityBackgroundService

Once the timer ticks, the service creates a new scope using the IServiceScopeFactory instance and resolves the IFirebaseCloudMessageService and ILogger<TokenValidityBackgroundService> dependencies. It then logs a message to indicate that it is checking the validity of device tokens and calls the CheckDeviceTokenValidityAsync method on the IFirebaseCloudMessageService instance.

Overall, this service is responsible for periodically checking the validity of device tokens used for sending push notifications to ensure that notifications can be sent successfully.

```
 protected override async Task ExecuteAsync(CancellationToken stoppingToken)
        {
            var timer = new PeriodicTimer(TimeSpan.FromHours(12));
            while (await timer.WaitForNextTickAsync(stoppingToken))
            {
                using (var scope = _serviceScopeFactory.CreateScope())
                {
                    var measurementSimulatorService = scope.ServiceProvider.GetRequiredService<IFirebaseCloudMessageService>();
                    var logger = scope.ServiceProvider.GetRequiredService<ILogger<TokenValidityBackgroundService>>();
                    logger.LogInformation("Checking device tokens validity");
                    await measurementSimulatorService.CheckDeviceTokenValidityAsync();
                }
            }
        }
```
