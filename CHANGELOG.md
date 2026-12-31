# Changelog

For API changes see the changelog at https://developers.eveonline.com/api-explorer.  
For generator library changes see https://github.com/OpenAPITools/openapi-generator/releases.

## Versioning scheme

- Major: This number is increased everytime when the client was generated from an updated
  OpenAPI definition file (that actually changed something in the generated client) or for any
  (other) breaking change.
- Minor: The compatibility date (see https://developers.eveonline.com/docs/services/esi/overview/#versioning)
  for which the client was generated in the format YYYYMMDD.
- Patch: Increased when the client was regenerated with a new minor or patch version of the
  generator library from the same OpenAPI definition file.

## Notable changes

### 18.20261119.0

- The OpenAPI specification file has been changed to version 3.0 (instead of 3.1).
  The generator for version 3.1 is still in the beta phase.
  This fixes an error in the type specifications for integers.
  In addition, some descriptions have been removed.

### 17.20261119.0

- Many endpoints under `/universe` have been removed, the replacement is the new SDE, see
  https://developers.eveonline.com/blog/the-sde-over-http-static-data-dynamically

### 15.20260818.0

- Some models have been renamed, deleted and added.

### 14.20260519.0

- Update to compatibility date 2026-05-19.
- Some model classes have been renamed, e.g. `SovereigntyMapGetInner` 
  to `CharactersStructuresMercenaryDensDetailSkyhook`

### 13.20251216.0

- Some model classes have been renamed, e.g. `CorporationsCorporationIdGet` is now `CorporationsDetail`.
- Some methods have a new optional parameter, `$if_modified_since`, but it is not always the
  last parameter.

### 8.20250826.0

Beta status.

- Some request bodies are now required. This changes the order of the parameters for the 
  respective methods.

### 7.20250826.0

Beta status.

- Updated to version 2025-08-26.

### 4.20200101.0

Beta status.

- The parameter `$x_compatibility_date` is now optional and has a default value. This also changes
  the order of the parameters.

### 2.20250802.0

Beta status.

- Switched to the new versioning scheme.

### 1.0.0

Beta status (not the routes themselves, but how the definition is written, which could create 
breaking changes in the generated client).

- Forked from https://github.com/tkhamez/swagger-eve-php.
- Generated from the new OpenAPI 3.1 definition.
- Added a patch for the format of the compatibility date.

In addition to the change in the PHP namespace, the biggest changes between `swagger-eve-php` and
`eve-api` are that many model classes have been renamed and each API method now requires the
`$x_compatibility_date` parameter. You can see all the changes in
[this commit](https://github.com/tkhamez/eve-api-php/commit/862d19140f6dfadf699d463e53be4d16b5fe2e72).
