# Mobile application

Mobile applications (iOS and Android) are developed using [Xamarin Forms](https://docs.microsoft.com/cs-cz/xamarin/xamarin-forms/). Therefore main logic and UI is defined in shared library and platform specific code is as minimals as it goes.  

## Implementation details

TODO DI

## Pages

As it's normal for Xamarin application is made of pages wrapped in NavigationPage that offers navigation between pages.
The content of page is separated to view that could have paired ViewModel for data binding. For easier binding there is also bunch of Converters that can be used in Xaml definition to convert binded value type.

### LoginPage

Application starts on LoginPage. On this page you can sign in/up using MojeId or open HTML page containing general information about purpose of application and other information.  
In case of sing in/out application use platform specific library for OpenId Connect authentication (AppAuth [iOS](https://www.nuget.org/packages/Xamarin.OpenId.AppAuth.iOS/) / [Android](https://www.nuget.org/packages/Xamarin.OpenId.AppAuth.Android/)). The library  is actually Xamarin wrapper to native libraries [AppAuth-iOS](https://github.com/openid/AppAuth-iOS) and [AppAuth-Android](https://github.com/openid/AppAuth-Android). This way the authentication flow is most secure according platform specific guidelines.

![Login page (iOS)](iOS/login.png)

### MainPage

TODO 

### ProductSearchPage

TODO

### HtmlPage

TODO

### Server connection

TODO
