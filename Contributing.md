# Contributing

## Disclaimer

It's our goal to provide a simple to use self-hosted music library, both from a UI and setup perspective.
Thus, MusicShare strives for a simple and intuitive UI design, as well as a easy to setup system architecture with few dependencies.

## Contributing

Feel free to pick items from the current [project board](https://github.com/yss14/musicshare/projects), open issues and pull requests.

## System Architecture

**Backend Services**: Our backend is powered by Node.JS, providing a GraphQL API to fetch and update data, as well as some REST routes for file upload.

**Database**: Data is stored in a Cassandra database, providing fast reads for big libraries.

**FileStorage**: The backend is able to support external file storage provider. Currently, only an adapter for Azure Blob Storage is provided

**Frontend**: The frontend part of MusicShare is backed by Single-Page React Application.

## Code Standards & Naming Conventions

- Choice between `type` and `interface` is up to you - choose what fits best for a particular usecase
- React props types are named in the followinw fashion `ComponentNameProps`
- Use object arguments instead of single ones for `n>=3` function arguments
- File naming
  - React Components: Pascalcase (e.g. `MyFancyComponent`)
  - Constructor(functions): Pascalcase (e.g. `SomeEntityService`)
  - Files containg types: Pascalcase (e.g. `SomeTypeAggregations`)
  - Util(function)s: Camelcase (e.g. `tryParseInt`), try to split functions into separate files
  - Typings: Kebabcase (e.g. `some-untyped-module.d.ts`)
  - Anything else: Camelcase

## Best Practices

- If avoidable, do not hard-code values, but use environment variables

## Backend Development

### Environment Variables

| Name                                             | Type      | Required | Default                       | Description                                                                             |
| ------------------------------------------------ | --------- | -------- | ----------------------------- | --------------------------------------------------------------------------------------- |
| `POSTGRES_HOST`                                  | `string`  | `false`  | `127.0.0.1`                   |                                                                                         |
| `POSTGRES_PORT`                                  | `number`  | `false`  | `5432`                        |                                                                                         |
| `POSTGRES_DATABASE`                              | `string`  | `false`  | `musicshare`                  |                                                                                         |
| `POSTGRES_PASSWORD`                              | `string`  | `true`   |                               |                                                                                         |
| `POSTGRES_USER`                                  | `string`  | `false`  | `postgres`                    |                                                                                         |
| `CLEAR_DATABASE`                                 | `boolean` | `false`  | `false`                       | Clears all table data on startup                                                        |
| `SEED_DATABASE`                                  | `boolean` | `false`  | `false`                       | Seeds cleared database with test data. Useful for development.                          |
|                                                  |           |          |                               |                                                                                         |
| `FRONTEND_BASEURL`                               | `string`  | `false`  | `http://localhost:3000`       | Url pointing to the frontend                                                            |
| `JWT_SECRET`                                     | `string`  | `true`   |                               | Unique secure random string                                                             |
| `ENABLE_PLAYGROUND`                              | `boolean` | `false`  | `false`                       | Enabling the GraphQL Playground reachable under `http(s)://<backendurl>/graphql`        |
|                                                  |           |          |                               |                                                                                         |
| `SETUP_USERNAME`                                 | `string`  | `false`  | `musicshare`                  | Username of the first user created on system setup                                      |
| `SETUP_PASSWORD`                                 | `string`  | `false`  | `WeLoveMusic`                 | Password of the first user created on system setup (should be changed afterwards!!)     |
| `SETUP_EMAIL`                                    | `string`  | `false`  | `donotreply@musicshare.rocks` | E-Mail of the first user created on system setup                                        |
| `SETUP_SHARE_NAME`                               | `string`  | `false`  | `MyShare`                     | Share name of the first user created on system setup                                    |
|                                                  |           |          |                               |                                                                                         |
| `DUPLICATE_DETECTION_NEAR_DUPLICATES_THRESHOULD` | `float`   | `false`  | `0.75`                        | Similarity threshould for near duplicate detection of new uploads (between 0.0 and 1.0) |
| `PUBLIC_REGISTRATION`                            | `boolean` | `false`  | `false`                       | Enabling public registration                                                            |
| `SHARE_QUOTA`                                    | `integer` | `false`  | `1.000.000.000.000`           | Quota (in bytes) applied to each library, defaults to 1TB                               |
|                                                  |           |          |                               |                                                                                         |
| `FILE_STORAGE_PROVIDER`                          | `enum`    | `false`  | `awss3`                       | `awss3` or `azureblob`                                                                  |
| `S3_ACCESS_KEY`                                  | `string`  | `true`   |                               | Required if storage provider is `awss3`                                                 |
| `S3_SECRET_KEY`                                  | `string`  | `true`   |                               | Required if storage provider is `awss3`                                                 |
| `S3_HOST`                                        | `string`  | `true`   |                               | Required if storage provider is `awss3`                                                 |
| `S3_BUCKET`                                      | `string`  | `false`  | `musicshare`                  |                                                                                         |
| `S3_REGION`                                      | `string`  | `false`  | default region of aws sdk     |                                                                                         |
| `AZURE_STORAGE_CONNECTION_STRING`                | `string`  | `true`   |                               | Required if storage provider is `azureblob`                                             |
| `AZURE_STORAGE_CONTAINER`                        | `string`  | `false`  | `musicshare`                  |                                                                                         |
| `FILE_STORAGE_ACCESS_TOKEN_EXPIRY`               | `integer` | `false`  | `30`                          | Validity of file access link in minutes for the music player                            |

## Frontend Development

### Environment Variables

| Name                               | Type      | Required | Default | Description                                                                       |
| ---------------------------------- | --------- | -------- | ------- | --------------------------------------------------------------------------------- |
| `REACT_APP_MUSICSHARE_BACKEND_URL` | `string`  | `true`   |         | Url pointing to end MusicShare endpoint, e.g. `https://api-demo.musicshare.rocks` |
| `REACT_APP_PUBLIC_REGISTRATION`    | `boolean` | `false`  | `false` | Enabling public registration (backend must also have this feature enabled!)       |
