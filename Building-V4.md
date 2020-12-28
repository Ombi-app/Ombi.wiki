This example i'll be using VSCode to edit the frontend

1. Clone the repo
1. Change branch to `feature/v4`
1. Install the .net core SDK (latest) https://dotnet.microsoft.com/download
1. Install [NodeJS](https://nodejs.org/en/download/) and Tools for Node.js Native Modules
1. Install [Yarn](https://yarnpkg.com/en/)
1. Set the env variable to development `$export ASPNETCORE_Environment=Development` or `$env:ASPNETCORE_ENVIRONMENT = "Development"` in Powershell 
1. In VSCode open up the folder `~src/Ombi/ClientApp`
1. In VSCode open up a new Terminal and run the following:
   1. yarn (wait for it to install all dependencies)
   1. yarn start
1. Go to ~/src/Ombi in the command line and run `dotnet run -- --host http://*:3577`

You can now make UI changes and it will use Hot Module Reloading to show the changes.

_If you are doing this on your server machine changing the environment will make your ombi install fail to run._
_Be sure to change the environment back to `production` to re-run ombi._