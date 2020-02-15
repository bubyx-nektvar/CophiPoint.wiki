# PHP Backend

## Introduction

This part of application is temporary and was developed mainly ass prove of concept for mobile application.  
Is made of simple php pages and class definitions (without any framework). Main purpose is to store and read data from 3 tables (see diagram below) and provide mediator with [MojeID](https://www.mojeid.cz/) that solves some [issues](#mojeid-issues-consideration).

![DB-diagram](DB.svg)

## Libraries

The only used library is [PHP OpenID Connect Basic Client](https://github.com/jumbojett/OpenID-Connect-PHP) that system use for authentication code flow with MojeID.

## Setup

Application is written for Apache server with PHP 7.2 (with pdo,json,http extension) and MySQL database.  

1. Get source codes from git
2. Get PHP libraries by running composer: `composer install`
3. Prepare DB
   1. Create DB scheme by running [createDB.sql](https://github.com/bubyx-nektvar/CophiPoint/tree/master/createDB.sql)
   2. Setup DB configuration in file [*./config/DB.php](https://github.com/bubyx-nektvar/CophiPoint/blob/master/TestPhpServer/config/DB.php)
4. Setup MojeID client
   1. Register MojeID client on https://mojeid.cz/consumer_admin/ (you might need to open twice there is missing redirect to origin after login)
   2. Set MojeID in configuration file [*./config/MojeId.php](https://github.com/bubyx-nektvar/CophiPoint/blob/master/TestPhpServer/config/MojeId.php)
5. Setup instance for group (club etc.) [see folowing section](#setup-your-instance-of-system)

### Setup your instance of system

Ass currently is application closely connected with mobile application you will need to generate/fabricate you OIDC information [see Instance definition](#instance-definition) and write this configuration to Xamarin application. Build mobile application and publish them on store (or distribute differently).  
Then you need to setup your static data that are presented to user see [static data](#static-data).

#### Instance definition

To connect your mobile app with server, you will need to setup configuration in server [LocalID.php](https://github.com/bubyx-nektvar/CophiPoint/blob/master/TestPhpServer/config/LocalID.php) and also in xamarin application sources:

- ClientID ~ is identification of your server OIDC that must be unique
- ClientSecret ~ is secret belonging to clientID that is used for authorization
- AllowedRedirectUrl ~ is custom scheme uri that redirects from browser to your mobile application

In Xamarin set them same to same values in [AuthConstants.cs](https://github.com/bubyx-nektvar/CophiPoint/blob/master/CophiPoint/Api/AuthConstants.cs)

#### Static Data

To lover mobile data usage data are cached in mobile. Caching is based on changing version number of static data. When updating static data you will need to update version (see [Update version](#update-version)).  
Data considered static are products.json, info.html, payment.html, api.json (described in following section).

##### Product definition

Mobile application is loading products from BE and caching them in file. Since products will not change frequently all products are defined in json file [products.json](https://github.com/bubyx-nektvar/CophiPoint/blob/master/TestPhpServer/api/products.json). Where product is made of:

```json
{
    "id":"unique identifier of product",
    "name":"description (title) of product",
    "image": "data uri of product image (consider using simple vector graphics)",
    "unit": "app currently supports only 'Grams' or 'MiliLiters'",
    "sizes":[
        {
            "unitsCount":0, //count of units specified before
            "totalPrice":0 //price of product in this size (currently supported only CZK)
        }
    ]
}
```

(Specification of [data uri](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URIs))

After changing definition you need to increment version of published data, so clients will download latest products (see [Update version](#update-version)).

#### Html pages

There are two html pages that are rendered in mobile application to give user some additional information about how application works. First page is [info.html](https://github.com/bubyx-nektvar/CophiPoint/blob/master/TestPhpServer/api/info/info.html) that should give user introduction about purposes of system, how it works and minimal user guide to mobile application. Second page is [payment.html](https://github.com/bubyx-nektvar/CophiPoint/blob/master/TestPhpServer/api/info/payment.html) that should inform user about group payments for groceries.

#### API definition ([api.json](https://github.com/bubyx-nektvar/CophiPoint/blob/master/TestPhpServer/api.json))

Purpose of this file is to simplify creation of custom backend and basically maps documented endpoints to actual files.
In this file you will need to change `domain` to your server url.

##### Update version

Currently is done that there is single version for all data that is sended in header `X-Static-Data-Version` (defined in `.htaccess` file) and also part of response for account information request.  
If version in account info response is changed mobile resets required version for all cached document to returned version. If mobile is trying to access document it checks if cached version is same as required version and if not download new version of document (and update current version to value in `X-Static-Data-Version` header).  

So for version update you need to update version returned in account response in file [Version.php](https://github.com/bubyx-nektvar/CophiPoint/blob/master/TestPhpServer/config/Version.php) and put same version to `.htaccess` file.

### MojeID issues consideration

The main problem with this provider is that it's deseigned as authenticator and because of that cannot be use for authorization. One big issue is that it doesn't support custom scheme redirect, that are needed to return to mobile application. Second problem is that it have restricted use of refresh_token (only for paid clients).