# CohpiPoint

## Introduction

Purpose of this application is record users consumption of shared food and drinks. So the refill of products is payed buy all based on their usage.  
This system is developed for students of unnamed school that share coffee in Czech republic and this way is designed. The idea is to create mobile application that uses for authentication MojeID and store users consumptions in some database that user can see his/her records and administrator can access summary report of all users-products consumption.  

## Security

Since the whole system is based on trust to user (user creates records), there might be some security gaps in recording process that are not solved.

## General Architecture

Project contains two main parts. First is Xamarin Application ([[for details see |Mobile-Application]]) that uses Xamarin.Forms for creating UI and in some special cases (OIDC authorization and system calls) is implemented in system base library (iOS or Android). Second part is PHP application ([[for details see |PHP-Application]]), that stores user's orders and process OIDC authorization (see [[Authorization details|Auth]]).
In graph below you can see main components and theirs relation.

![App components](GeneralRelation.svg)

## REST API

Communication between mobile and server is defined in apiry. You can import definition from [apiary.apib](https://github.com/bubyx-nektvar/CophiPoint/blob/master/apiary.apib).  
