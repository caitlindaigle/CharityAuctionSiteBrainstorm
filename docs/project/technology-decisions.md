# Technology Decisions

This document outlines the technology decisions made for the project, including the rationale and considerations behind each choice.

* [Hosting](#hosting) - what web host to use
* [Language](#language) - what programming language to use
  * python?
  * typescript?
  * go?
  * rust?
  * [Framework](#framework) - what web framework(s) to use (depends on language selection)
* [Database](#database) - what data store solution(s) to use
  * flat file? 
  * sql (eg postgres)?
  * datalake (eg s3 / iceberg)?
* [Authentication](#authentication) - what identity provider to use
  * Detailed analysis can be found [here](docs/modules/identity-auth/identity-provider-evaluation.md)
* [CI/CD](#ci-cd)
* [Logging and monitoring](#logging-and-monitoring) - how do we handle logs and alerts?
  * flat files for now?
  * cloud logging?
* [Versioning](#versioning) - source version control
  * github?
  * bitbucket?
  * gitlab?
* [Deployment](#deployment) - how is this app deployed?



