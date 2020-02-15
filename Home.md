# CohpiPoint

## General Architecture

Project contains two main parts. First is Xamarin Application that uses Xamarin.Forms for creating UI and in some special cases (OIDC authorization and system calls) is implemented in system base library (iOS or Android). Second part is PHP application, that stores user's orders and process OIDC authorization (see [[Authorization details|Auth]]).
In graph below you can see main components and theirs relation.

![App components](GeneralRelation.svg)
