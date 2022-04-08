This is where all types are explored, configurations explained and you can understand exactly what you're adding to your project.

# WebHelpDeskProvider

React component used to allow its children to call the [useWebHelpDesk](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#usewebhelpdesk) hook. It receives props of the type `PropsWithChildren<WebHelpDeskConfig>`. Read about the configuration options here.


# WebHelpDeskConfig

Is the combination of the [CommonWebHelpDeskConfig](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#commonwebhelpdeskconfig) with either [AbsoluteWebHelpDeskConfig](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#absolutewebhelpdeskconfig) or [ModalWebHelpDeskConfig](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#modalwebhelpdeskconfig). Making it clear: props specified in `CommonWebHelpDeskConfig` are always available, while props specified in `AbsoluteWebHelpDeskConfig` are only available if you use `useModal: false`, and props specified in `ModalWebHelpDeskConfig` are only available if you use `useModal: true | undefined`.

## CommonWebHelpDeskConfig

Shared between [AbsoluteWebHelpDeskConfig](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#absolutewebhelpdeskconfig) and [ModalWebHelpDeskConfig](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#modalwebhelpdeskconfig). Always available.

### uri (string)

Only prop required, must be a uri pointing to an html in the web or in the filesytem.

### activityIndicatorEnabled (boolean)

Defaults to true. If true, will created a centered activity indicator to be showed while the help desk widget loads (the body in the html must be transparent). Every prop in an [ActivityIndicator](https://reactnative.dev/docs/activityindicator) may be passed using  and will override the default ones.

### activityIndicatorProps ([ActivityIndicator](https://reactnative.dev/docs/activityindicator#props))

## AbsoluteWebHelpDeskConfig

## ModalWebHelpDeskConfig


# useWebHelpDesk