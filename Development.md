This page is intended to help developers build and test this project.

# Tools

The following tools are used to develop this project (others may be used):

* Visual Studio 2013 (Update 5).
* Resharper 2016.2.2 - for coding standards and NUnit test runner
* NCrunch 3.1.0.1 - for TDD

# Environment

The only special thing that must be setup in your development environment, is if you are running the integration tests, you are going to need to install your own ServiceStack license, since this project builds and runs more than the [10] free allocation of service operations.

**WARNING:**  Without your ServiceStack license installed, some of the integration tests will fail.

## Install Your ServiceStack license

(because we are not allowed to publish a ServiceStack license that we can share, you must have your own).

This project will depend on your service stack license being registered as an ENVIRONMENT Variable, which is option (c) on for licensing: https://servicestack.net/download


**SERVICESTACK_LICENSE**