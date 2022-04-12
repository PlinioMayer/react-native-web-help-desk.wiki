This is where all types are explored, configurations explained and you can understand exactly what you're adding to your project.

# WebHelpDeskProvider

React component used to allow its children to call the [useWebHelpDesk](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#usewebhelpdesk) hook. It receives props of the type `PropsWithChildren<WebHelpDeskConfig>`. Read about the configuration options [here](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#webhelpdeskconfig).


# WebHelpDeskConfig

Is the combination of the [CommonWebHelpDeskConfig](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#commonwebhelpdeskconfig) with either [AbsoluteWebHelpDeskConfig](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#absolutewebhelpdeskconfig) or [ModalWebHelpDeskConfig](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#modalwebhelpdeskconfig). Making it clear: props specified in `CommonWebHelpDeskConfig` are always available, while props specified in `AbsoluteWebHelpDeskConfig` are only available if you use `useModal: false`, and props specified in `ModalWebHelpDeskConfig` are only available if you use `useModal: true | undefined`.

## CommonWebHelpDeskConfig

Shared between [AbsoluteWebHelpDeskConfig](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#absolutewebhelpdeskconfig) and [ModalWebHelpDeskConfig](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#modalwebhelpdeskconfig). Always available.

### uri (string)

Only prop required, must be a uri pointing to an html in the web or in the filesytem.

***

### activityIndicatorEnabled (boolean)

Defaults to true. If true, will created a centered activity indicator to be showed while the help desk widget loads (the body in the html must be transparent). Every prop in an [ActivityIndicator](https://reactnative.dev/docs/activityindicator) may be passed using  and will override the default ones.

***

### activityIndicatorProps ([ActivityIndicatorProps](https://reactnative.dev/docs/activityindicator#props))

Defaults to:

```tsx
<ActivityIndicator color="blue" size="large" {...props.activityIndicatorProps} />
```

***

### webviewProps ([WebViewProps](https://github.com/react-native-webview/react-native-webview/blob/master/docs/Reference.md))

Defaults to:

```tsx
<WebView
    style={{backgroundColor: 'transparent'}}
    containerStyle={{
        position: 'absolute',
        top: 0,
        bottom: 0,
        left: 0,
        right: 0
    }}
    source={{uri: props.uri}}
    allowFileAccess
    onMessage={onMessage}
    onLoadEnd={onLoadEnd}
    {...props.webViewProps}
/>
```

***

### initScript (boolean)

injected using [webView.injectScript(initScript)](https://github.com/react-native-webview/react-native-webview/blob/master/docs/Guide.md#the-injectjavascript-method) in the [onLoadEnd](https://github.com/react-native-webview/react-native-webview/blob/master/docs/Reference.md#onloadend) event.

***

## ModalWebHelpDeskConfig

Configurations used when the property `useModal` is set to `true` or if unset as it is the default true is its default value.

### modalProps ([ModaProps](https://reactnative.dev/docs/modal#props))

Defaults to:

```tsx
<Modal
    animationType="slide"
    transparent={true}
    visible={webHelpDesk.isOpened}
    onRequestClose={close}
    {...props.modalProps}
>
    {/* ... */}
</Modal>
```

***

## AbsoluteWebHelpDeskConfig

Configurations used when the property `useModal` is set to `false`.

### openScript

Script executed using [webView.injectScript(openScript)](https://github.com/react-native-webview/react-native-webview/blob/master/docs/Guide.md#the-injectjavascript-method) every time the [useWebHelpDesk.open](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#open) is called.

### closeScript

Script executed using [webView.injectScript(closeScript)](https://github.com/react-native-webview/react-native-webview/blob/master/docs/Guide.md#the-injectjavascript-method) every time the [useWebHelpDesk.open](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#close) is called.

***

# useWebHelpDesk

hook to give easy access to the context provided by the [WebHelpDeskProvider](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#webhelpdeskprovider) which is of the type [WebHelpDesk](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#webhelpdesk). Please note that if the `useWebHelpDesk()` hook is called outside of the `WebHelpDeskProvider` it will throw [WebHelpDeskError](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#webhelpdeskerror)s with the message "WebHelpDesk not initialized" for the method `open` and `close`, and the method `injectScript` will be undefined. In simple words: outside `WebHelpDeskProvider` the `useWebHelpDesk` hook is useless.

## WebHelpDesk

Type stored in the context provided by the [WebHelpDeskProvider](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#webhelpdeskprovider) and reached through the hook [useWebHelpDesk](https://github.com/PlinioMayer/react-native-web-help-desk/wiki/API#usewebhelpdesk). It is a "control panel" for the web help desk and exposes methods to show, hide and inject scripts to it. It is also useful to keep track of the current web help desk state (is it ready to use? The webview has already started?).

### open

### close

***

# WebHelpDeskError
