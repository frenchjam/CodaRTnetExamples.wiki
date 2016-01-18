Welcome to the CodaRTnetExamples wiki!

This repository contains C++ software to demonstrate the functionality of the Coda RTnet SDK. 

The 'solution file' is _**CodaRTnetExamples.sln**_. 

Configuration information with respect to the current RTnet server configuration that is required at compile time can be found at _**CodaRTnetCommon/CodaRTnetCommon.h**_. 

The projects to generate the various executables are:

## CodaRTnetAcquisition

Shows how to acquire a time-series of data at a constant rate.

## CodaRTnetMonitor

Monitor the visibility of markers in real time and show the position of one of them.

## CodaRTnetAlignment

Use 3 markers to define the local axes so that data can be combined from multiple Coda units.