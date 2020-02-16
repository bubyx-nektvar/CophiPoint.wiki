# Mobile application

Mobile applications (iOS and Android) are developed using [Xamarin Forms](https://docs.microsoft.com/cs-cz/xamarin/xamarin-forms/). Therefore main logic and UI is defined in shared library and platform specific code is as minimals as it goes.  

## Implementation details

The application can be logically separated to 3 parts. UI definition (see [pages](#pages)), HTTP communication and data managment services (with DI).

### Dependency injection

There are two used DI systems. One is [TinyIoC](https://github.com/grumpydev/TinyIoC) that is used for general configuration of services (registration is in App.xaml.cs) and second is Xamarin's [DependencyService](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/dependency-service/) that is used for invocation of native services.

### Server communication

For communication with server is used HttpClient with custom DelegatingHandlers and native HttpMessageHandler. There are also classes for API calls with actual object types, that are using ApiConnectionService (general http message handling service). Authorization, response http status and caching is managed by these custom delegating handlers.

## Pages

As it's normal for Xamarin application is made of pages wrapped in NavigationPage that offers navigation between pages.
The content of page is separated to view that could have paired ViewModel for data binding. For easier binding there is also bunch of Converters that can be used in Xaml definition to convert binded value type.

### LoginPage

Application starts on LoginPage. On this page you can sign in/up using MojeId or open HTML page containing general information about purpose of application and other information.  
In case of sing in/out application use platform specific library for OpenId Connect authentication (AppAuth [iOS](https://www.nuget.org/packages/Xamarin.OpenId.AppAuth.iOS/) / [Android](https://www.nuget.org/packages/Xamarin.OpenId.AppAuth.Android/)). The library  is actually Xamarin wrapper to native libraries [AppAuth-iOS](https://github.com/openid/AppAuth-iOS) and [AppAuth-Android](https://github.com/openid/AppAuth-Android). This way the authentication flow is most secure according platform specific guidelines.

<figure>
    <img alt="Login page (iOS)" src="iOS/login.png" width="200"/>
    <img alt="Login page (Android)" src="droid/login.png" width="200"/>
  <figcaption style="text-align: center;">Login page</figcaption>
</figure>

### MainPage

Main page is most complex part of application its mainly consists of CarouselView for swiping between products and purchase history list inside custom slide up panel and a lot of interaction items like size selection list, favorite item marking, etc. Therefor it's divided to multiple views and components.

#### Main page

<figure >
    <img alt="Main page (iOS)" src="iOS/main.png" width="200"/>
    <img alt="Main page (Android)" src="droid/main.png" width="200"/>
  <figcaption style="text-align: center;">Main page</figcaption>
</figure>
<figure>
    <img alt="Purchase history list (iOS)" src="iOS/history.png" width="200"/>
    <img alt="Purchase history list (Android)" src="droid/history.png" width="200"/>
  <figcaption style="text-align: center;">Purchase history list</figcaption>
</figure>
<figure>
    <img alt="Size selection list (iOS)" src="iOS/main-sizes.png" width="200"/>
    <img alt="Size selection list (Android)" src="droid/main-sizes.png" width="200"/>
  <figcaption style="text-align: center;">Size selection list</figcaption>
</figure>

### ProductSearchPage

Product search page contains list of all products, and search bar which is filtering shown list. After click on item you will be redirected back on main page with selected product. The search bar is looking for product names that contains written phrase (case ignored).

<figure>
    <img alt="Search page (iOS)" src="iOS/search.png" width="200"/>
    <img alt="Search page (Android)" src="droid/search.png" width="200"/>
  <figcaption style="text-align: center;">Product search page</figcaption>
</figure>

### HtmlPage

This is most simple page in application that actually display single file HTML in WebView. As mentioned the fail must be single file and any links outside of file are forbidden (won't be loaded). It should be really simple text only with information maybe some *url data* encoded images.

<figure>
    <figure>
        <img alt="General info page (iOS)" src="iOS/info.png" width="200"/>
        <img alt="General info page (Android)" src="droid/info.png" width="200"/>
    </figure>
  <figcaption style="text-align: center;">General info page</figcaption>
</figure>

<figure>
    <figure>
        <img alt="Payment info page (iOS)" src="iOS/payments.png" width="200"/>
        <img alt="Payment info page (Android)" src="droid/payments.png" width="200"/>
    </figure>
  <figcaption style="text-align: center;">Payments page</figcaption>
</figure>
