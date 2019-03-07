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