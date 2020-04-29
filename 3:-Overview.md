## General

### Home
Home configuration is imported by making a GET request to the rekommend-api endpoint.
```
{endpoint}/config/general
```

### Positive outcome
Positive outcome is imported by making a GET request to the rekommend-api endpoint.
```
{endpoint}/config/positive-outcome
```

## Journeys

Journeys are imported for configuration by making a GET request to the rekommend-api endpoint.
```
{endpoint}/journeys/
```

A journey is administrated by making a POST, PUT, DELETE requests to the rekommend-api endpoint.
```
{endpoint}/journeys/{journey-id}
```

### Features
* Create new journey
* Select/Load an existing journey
* Validate a journey
* Update a journey
* Delete a journey

## Resources

Resources are imported for configuration by making a GET request to the rekommend-api endpoint.
```
{endpoint}/resources/
```

A resource is administrated by making a POST, PUT, DELETE requests to the rekommend-api endpoint.
```
{endpoint}/resources/{resource-id}
```

### Features
* Create new resource
* Select/Load an existing resource
* Validate a resource
* Update a resource
* Delete a resource