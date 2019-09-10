## Motivation
Say we know that our Dynatrace monitored application has 3 requests that are all being grouped into the "Requests to public networks" bucket. We know that there are actually 3 logical applications we want those requests to be mapped to. The [service detection rules API](https://www.dynatrace.com/support/help/extend-dynatrace/dynatrace-api/configuration-api/service-api/detection-rules/) is what we need to use to tell Dynatrace how to group these.

The solution is straightforward enough however it can be a challenge to know exactly which combination of rules need to be used to get the exact behavior we want, especially if this is our first time using this API. 

With this traffic simulator we can play back any combination of requests we would like so that we can test our configurations with ease without having to use a "live" environment and risk affecting monitoring.
## Walkthrough
Say the requests we'd like to test are:
* https://example.com/
* https://blog.example.com/
* https://example.com/admin

First we need to these request to the config file we'll be using:

[[walkthrough-yaml.PNG|yaml]]



