Program.cs is resposible for initializing applications

Registering configuration from json file
```
builder.Configuration.AddJsonFile($"appsettings.{Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT")}.json", true, true);
```

Registering `Serilog` as logger for appliacation
```
builder.Host.UseSerilog((context, lc) => lc.ReadFrom.Configuration(builder.Configuration).Enrich.FromLogContext());
```

Getting connection string from configuration. Adding `AirlyDbContext` and using SqlServer for mapping properties
```
var connectionString = builder.Configuration.GetConnectionString("AirlyDb");
builder.Services.AddDbContext<AirlyDbContext>(x => x.UseSqlServer(connectionString));
```

Registering repositories in Dependency Injection
```
builder.Services.AddScoped<IMeasurementRepository, MeasurementRepository>();
builder.Services.AddScoped<IInstallationsRepository, InstallationsRepository>();
builder.Services.AddScoped<IAlertDefinitionsRepository, AlertDefinitionsRepository>();
builder.Services.AddScoped<IAlertsRepository, AlertsRepository>();
```

Registering services in Dependency Injection
```
builder.Services.AddScoped<IMeasurementsService, MeasurementsService>();
builder.Services.AddScoped<IAlertsService, AlertsService>();
builder.Services.AddScoped<IAlertDefinitionsService, AirlyMonitor.Services.AlertDefinitionsService>();
builder.Services.AddScoped<IInstallationsService, InstallationsService>();
builder.Services.AddScoped<IAirlyApiService, AirlyApiService>();
builder.Services.AddScoped<IHttpService, HttpService>();
```

Registering CORS rules from configuration
```
builder.Services.AddCors(options =>
{
    options.AddDefaultPolicy(
        policy =>
        {
            var cors = builder.Configuration.GetSection("CORS:origins").Get<string[]>();
            policy
                .WithOrigins(cors)
                .AllowAnyMethod()
                .AllowAnyHeader();
        });
});
```

Authentication and authorization is handled by built-in middlewares. Authentication is handled by identity server. Token has scope which is required by authorization middleware

```
builder.Services.AddAuthentication("Bearer")
           .AddJwtBearer("Bearer", options =>
           {
               options.Authority = builder.Configuration.GetSection("Auth:Authority").Get<string>();

               options.TokenValidationParameters = new TokenValidationParameters
               {
                   ValidateAudience = false
               };
           });

builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("ApiScope", policy =>
    {
        policy.RequireAuthenticatedUser();
        policy.RequireClaim("scope", "api");
    });
});

```
Swaschbuckle is responsible for genereting `swagger.json` and creating `swagger-ui` page

```
app.UseSwagger();
app.AddSwaggerUI(builder.Configuration);
```

Swagger initialization has been moved to extention method
```
 public static class SwaggerExtentions
    {
        public static void AddSwagger(this IServiceCollection services, IConfiguration configuration)
        {
            services.AddSwaggerGen(options =>
            {
                var scheme = new OpenApiSecurityScheme
                {
                    In = ParameterLocation.Header,
                    Name = "Authorization",
                    Flows = new OpenApiOAuthFlows
                    {
                        AuthorizationCode = new OpenApiOAuthFlow
                        {
                            AuthorizationUrl = new Uri(configuration.GetSection("Swagger:AuthorizationUrl").Get<string>()),
                            TokenUrl = new Uri(configuration.GetSection("Swagger:TokenUrl").Get<string>())
                        }
                    },
                    Type = SecuritySchemeType.OAuth2
                };

                options.AddSecurityDefinition("OAuth", scheme);

                options.AddSecurityRequirement(new OpenApiSecurityRequirement
                {
                    {
                        new OpenApiSecurityScheme
                        {
                            Reference = new OpenApiReference { Id = "OAuth", Type = ReferenceType.SecurityScheme }
                        },
                        new List<string> { }
                    }
                });
            });
        }
```
SwaggerUI uses OAuth PKCE authentication method for getting token
```
        public static void AddSwaggerUI(this WebApplication app, IConfiguration configuration) 
        {
            app.UseSwaggerUI(options =>
            {
                options.SwaggerEndpoint("/swagger/v1/swagger.json", "v1");
                options.RoutePrefix = string.Empty;
                options.OAuthClientId(configuration.GetSection("Swagger:Client").Get<string>());
                options.OAuthClientSecret(configuration.GetSection("Swagger:Secret").Get<string>());
                options.OAuthScopes(configuration.GetSection("Swagger:Scopes").Get<string>());
                options.OAuthUsePkce();
                options.EnablePersistAuthorization();
            });
        }
```