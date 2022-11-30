# OpenIddict serviceCollection extentions

```
 services.AddOpenIddict()
               .AddCore(options =>
               {
                   options.UseEntityFrameworkCore()
                       .UseDbContext<IdentityDbContext>();
               })
               .AddServer(options =>
               {
                   ... 
               });
```

## Assigning routes for endpoints
```
 options
    .SetAuthorizationEndpointUris("/connect/authorize")
    .SetTokenEndpointUris("/connect/token")
    .SetUserinfoEndpointUris("/connect/userinfo")
    .SetIntrospectionEndpointUris("/connect/introspect");
```

## Assigning authorization flows
```
 options
    .AllowClientCredentialsFlow()
    .AllowAuthorizationCodeFlow()
    .RequireProofKeyForCodeExchange();
```

## Adding certificates for token encryption
```
 options
     .AddDevelopmentSigningCertificate()
     .AddDevelopmentEncryptionCertificate()
     .DisableAccessTokenEncryption();
```

## Registering scopes and token lifetimes
```
 options.RegisterScopes("api");
 options.SetAccessTokenLifetime(TimeSpan.FromDays(360));
 options.SetIdentityTokenLifetime(TimeSpan.FromDays(360));
```

## Setting options for endpoints
```
options
    .UseAspNetCore()
    .DisableTransportSecurityRequirement()
    .EnableTokenEndpointPassthrough()
    .EnableAuthorizationEndpointPassthrough()
    .EnableUserinfoEndpointPassthrough();
```
