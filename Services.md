# HttpService

Http service is used for sending requests to given urls

Get is used for sending GET request. Response is getting deserialized to given generic type. Api key is added to Header from options. Errors are logged.

```
public async Task<T> Get<T>(string url) where T : class
        {
            _logger.LogInformation($"sending GET request to {url}");
            var httpRequestMessage = new HttpRequestMessage(HttpMethod.Get, url)
            {
                Headers =
                {
                    { "apikey", _options.ApiKey },
                }
            };

            var httpClient = _httpClientFactory.CreateClient();
            var httpResponseMessage = await httpClient.SendAsync(httpRequestMessage);


            if (httpResponseMessage.IsSuccessStatusCode)
            {
                var stringStream = await httpResponseMessage.Content.ReadAsStringAsync();
                using var contentStream = await httpResponseMessage.Content.ReadAsStreamAsync();


                _logger.LogInformation($"message sent successfully");
                return await JsonSerializer.DeserializeAsync<T>(contentStream, new JsonSerializerOptions
                {
                    PropertyNameCaseInsensitive = true
                });
            }

            _logger.LogError($"Error while sending message status code: {httpResponseMessage.StatusCode}");
            return null;
        }
```
Post is used for sending POST requests. Body is serialized to string. Response is getting deserialized to given generic type. Api key is added to Header from options. Errors are logged.
```
 public async Task<T> Post<T, U>(string url, U body) where T : class
        {
            _logger.LogInformation($"sending POST request to {url}");
            var content = new StringContent(JsonSerializer.Serialize(body), Encoding.UTF8, Application.Json);
            var httpRequestMessage = new HttpRequestMessage(HttpMethod.Post, url)
            {
                Headers =
                {
                    { "apikey", _options.ApiKey },
                },
                Content = content
            };

           
            var httpClient = _httpClientFactory.CreateClient();
            var httpResponseMessage = await httpClient.SendAsync(httpRequestMessage);


            if (httpResponseMessage.IsSuccessStatusCode)
            {
                using var contentStream = await httpResponseMessage.Content.ReadAsStreamAsync();

                _logger.LogInformation($"message sent successfully");
                return await JsonSerializer.DeserializeAsync<T>(contentStream);
            }

            _logger.LogError($"Error while sending message status code: {httpResponseMessage.StatusCode}");
            return null;
        }
```