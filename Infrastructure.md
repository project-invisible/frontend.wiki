## Architecture
The application is separated into the map, the left sidebar and additional pages with static content that can be selected via the top navigation bar. For most actions users don't have to be logged in, as searching for universities or viewing the assesments of an university. Also the static content is accessible for everyone. 

However, some actions are restricted to logged in users. This concers leaving an assessment, giving feedback, reporting users and adding entries to "Gender diverse cultures". Users can have the different roles "User", "Moderator" and "Admin". Only Moderators and Admins are able to see reported users and assesments and the feedback by users.

## Used Technologies
The application was bootstrapped with Create-React App, Jest and Typescript. It uses Material-UI as an UI framework. For state management Redux is being used. 

For the creation of the map, react-leaflet and some additional leaflet packages are used. For server communication "fetch" is in use.

To be able to merge a Pull Request, all tests have to be successful. The test are run with Travis. On every change to the master branch, a new build is triggered and the changes are deployed with the help of Travis to the server.

## Internationalization
Currently, there is no Internaionalization implemented.

## Outlook
During the contextual design process we developed mutliple ideas that we weren't possible to realize yet. All of these ideas are collected as issues and we welcome everyone who wants to help implementing them in the future.