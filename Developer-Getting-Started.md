## Local Development
### Requirements
- nodejs
- npm
- docker
- docker-compose

### Local Database Server
You can run the local database server with the following docker-compose command.  
`docker-compose up db`  
This may require sudo permission elevation depending on your docker installation. The base database volume with all cards preloaded will be made available when it is ready.

### Local Node Server
Simply install dependencies and run the dev script.
`npm install`
`npm run dev`
The dev script will run the frontend and backend in development mode with live reloading concurrently.  The frontend is viewable at http://localhost:4200 and the api can be accessed from http://localhost:3333.

### VsCode Users
Install the recommended extensions in .vscode/extensions.json to ensure your editor is configured like everyone else.

