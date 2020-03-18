## Architecture
There exist separate repositories for the frontend and the backend. Currently you are in the frontend of the application. Front- and backend communicate with the help of a REST Api. The Rest API is documented in the backend.

The application is separated into the map, the left sidebar and additional pages with static content that can be selected via the top navigation bar. For most actions users don't have to be logged in, as searching for universities or viewing the assesments of an university. Also the static content is accessible for everyone. 

However, some actions are restricted to logged in users. This concers leaving an assessment, giving feedback, reporting users and adding entries to "Gender diverse cultures". Users can have the different roles "User", "Moderator" and "Admin". Only Moderators and Admins are able to see reported users and assesments and the feedback by users.

## Used Technologies
The application was bootstrapped with Create-React App, Jest and Typescript. It uses Material-UI as an UI framework. For state management Redux is being used. React is being used in version 16.12.0 and hooks are available and used in the application.

There exists one folder called "types" where all Typescript Interfaces can be found.

For the creation of the map, [react-leaflet](https://react-leaflet.js.org/) and some additional leaflet packages are used. For server-side communication the library "fetch" is in use.

To be able to merge a Pull Request, all tests have to be successful. The test are run with Travis. On every change to the master branch, a new build is triggered and the changes are deployed with the help of Travis to the server.

## Internationalization
Currently, there is no Internaionalization implemented.

## Outlook
During the contextual design process we developed mutliple ideas that we weren't possible to realize yet. All of these ideas are collected as issues and we welcome everyone who wants to help implementing them in the future.