# Introduction

This project was developed using Typescript as programming language (so far, no Javascript, but wouldn't be a problem) and Eslint as the linter. It also has been managed entirely by yarn as not to mess with the lockfiles and finally get rid of those annoying "another lockfile found!" messages. Following the pythonic approach "we're all grown up here", is the projects philosophy to keep every single piece of the code exportable and available, and every single component fully customizable through props (if you need a prop currently not passed, just make a pull request or let me know).


# Naming convention

The code style proposed for Typescript for variables, methods, classes and such is all followed and reinforced by the linter. The files on the other hand follow this logic: if it's .ts a file exporting simple objects, variables, functions etc., it will follow a more Typescript(ish) filename using Kebab Case (this is also used when declaring hooks.). Now, if the file is .tsx with a react export default component, then Pascal Case will be used.


# Files and directories

This is a guide through the project files to help understand the project and maybe guide a contribution. If you're interested in put something to work, check the [API](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API) page.


## index.ts

Every folder in the project must haven and index.ts exporting all the content in the files inside the folder. This will help customization and development.


## [types.ts](https://github.com/PlinioMayer/react-native-web-help-desk/blob/master/src/types.ts)

All the types declared in the project must come here. This will help us track the available types and avoid having two types doing the same job.

## [const.ts](https://github.com/PlinioMayer/react-native-web-help-desk/blob/master/src/const.ts)

If there's a constant value appearing throughout the project, it must be declared here, it's the same principle used in the `types.ts` file.


## [WebHelpDeskProvider.tsx](https://github.com/PlinioMayer/react-native-web-help-desk/blob/master/src/const.ts)

This file has three main objectives: expose the [WebHelpDeskContext](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/Project#webhelpdeskcontextts) in a "programmer friendly" way, setting the context value and deciding whether to use an [AbsoluteWebHelpDesk](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/Project#absolutewebhelpdesktsx) or a [ModalWebHelpDesk](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/Project#modalwebhelpdesktsx).


## [context](https://github.com/PlinioMayer/react-native-web-help-desk/blob/master/src/context)

This is reserved to contexts created using [React Context](https://en.reactjs.org/docs/context.html), but may be further used to keep contexts created using Redux and similar.

### [WebHelpDeskContext.ts](https://github.com/PlinioMayer/react-native-web-help-desk/blob/master/src/context/WebHelpDeskContext.ts)

This is the main project context and it's mainly used to make the [useWebHelpDesk](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/Project#use-web-help-deskts) hook available to all its children.


## [components](https://github.com/PlinioMayer/react-native-web-help-desk/blob/master/src/components)

A folder to contain all the react components used in the project.

### [AbsoluteWebHelpDesk.tsx](https://github.com/PlinioMayer/react-native-web-help-desk/blob/master/src/components/AbsoluteWebHelpDesk.tsx)

Component that mounts the Webview once and keep it alive while its [WebHelpDeskProvider](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/Project#webhelpdeskprovidertsx) parent is mounted. It's basically an absolute positioned View with varying height.

### [ModalWebHelpDesk.tsx](https://github.com/PlinioMayer/react-native-web-help-desk/blob/master/src/components/ModalWebHelpDesk.tsx)

Component that uses a [React Native Modal](https://reactnative.dev/docs/modal) that remounts the Webview every time it is reopened.


## [hooks](https://github.com/PlinioMayer/react-native-web-help-desk/blob/master/src/hooks)

A folder to contain all the react hooks used in the project.

### [use-web-help-desk.ts](https://github.com/PlinioMayer/react-native-web-help-desk/blob/master/src/hooks/use-web-help-desk.ts)

A simple wrapper around the React's `useContext` hook, exposing the [WebHelpDeskContext](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/Project#webhelpdeskcontextts).


