## APIs on kpt

There are APIs in order to create or upload your kit apps as a package on kpt.

### `POST` /api/v1/apps

This is an endpoint to create new app.

#### Parameters

- **token** (required) : Please put your API token.
- **name** (required) : Name of the app.
- **appid** (required) : Application ID on kpt.
- **desc** : Description of the app.

### `POST` /api/v1/apps/:appid/versions

This is an endpoint to create new version to an app.

#### Parameters

- **token** (required) : Please put your API token.
- **name** (required) : Name of the version.
- **path** (required) : Path of `define.json`.
- **desc** : Description of the version.

### `GET` /api/v1/apps/

### `GET` /api/v1/apps/:appid

### `GET` /api/v1/users/

### `GET` /api/v1/users/:name