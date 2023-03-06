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