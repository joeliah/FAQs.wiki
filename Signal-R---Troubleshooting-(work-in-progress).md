# Troubleshooting SignalR.  

### Setup Log analytics azure- [SignalR Log analytics](https://docs.microsoft.com/en-us/azure/azure-signalr/signalr-tutorial-diagnostic-logs)
* Collection - Collection of the log event. Allowed values are: Connection, Authorization and Throttling
* OperationName - Operation name of the event (ConnectionAborted )
* ConnectionId
* Errors - - Connection count reaches limit, Internal server transient error, Service reloading etc

### Setup Logging - [SignalR Logging](https://docs.microsoft.com/en-us/aspnet/core/signalr/diagnostics?view=aspnetcore-3.1)
* Set logging on server or client
* Set connection - HubConnectionBuilder with Configure Logging
* Set logging to debug/console/file
* Set logLevel  

Basics of Logging [More on Logging](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging/?view=aspnetcore-3.1)  

### Enable Tracing - [Setup Tracing for SignalR](https://docs.microsoft.com/en-us/aspnet/signalr/overview/testing-and-debugging/enabling-signalr-tracing) 
* Set Tracing on server (on server (function/website/webjob/VMs etc) or Client (console/mobile)  
* Set Tracing on the different Transport types.   
* Configure the trace level to verbose for all diagnostics.  



Basics of Tracing -
[Trace](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.trace?view=netframework-4.8)
[TraceLevel](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.tracelevel?view=netframework-4.8)
[TraceListener](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.tracelistener?view=netframework-4.8)



### Performance Metrics/Counters - [SignalR Performance](https://docs.microsoft.com/en-us/aspnet/signalr/overview/performance/signalr-performance) 
* Setup performance counter (signalr.exe)  
Connection metrics  
Message metrics  
Message bus metrics  
Error metrics  
Scaleout metrics

  
* Tune server 
applicationPool maxConcurrentRequestsPerCPU="20000"  
processModel autoConfig="false" requestQueueLimit="250000"  
DefaultMessageBufferSize  
appConcurrentRequestLimit

* Reduce memory by reducing the size of message.
 
Some FAQs  
https://github.com/SignalR/SignalR/wiki/Faq

https://docs.microsoft.com/en-us/aspnet/signalr/overview/testing-and-debugging/troubleshooting

Azure SignalR Service FAQ (docs.microsoft.com)  
https://docs.microsoft.com/bs-latn-ba/azure/azure-signalr/signalr-resource-faq