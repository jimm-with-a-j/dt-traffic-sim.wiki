## Motivation
Say we know that our Dynatrace monitored application has 3 requests that are all being grouped into the "Requests to public networks" bucket. We know that there are actually 3 logical applications we want those requests to be mapped to. The [service detection rules API](https://www.dynatrace.com/support/help/extend-dynatrace/dynatrace-api/configuration-api/service-api/detection-rules/) is what we need to use to tell Dynatrace how to group these.

The solution is straightforward enough however it can be a challenge to know exactly which combination of rules need to be used to get the exact behavior we want, especially if this is our first time using this API. 

With this traffic simulator we can play back any combination of requests we would like so that we can test our configurations with ease without having to use a "live" environment and risk affecting monitoring.
## Walkthrough
Say the requests we'd like to test are:
* https://example.com/
* https://blog.example.com/
* https://example.com/admin

First we need to add these requests to the config file we'll be using:

[[walkthrough-yaml.PNG|yaml]]

We then run our script as below (supplying the config file from above):

[[running-script.png|running the script]]

And check what we see in the UI:

[[before-rules-ui.png|The UI before our rules are added]]

The cool thing about simulating these requests using the Python SDK is that no requests are actually ever made so you have complete control over how these requests will appear to Dynatrace. Notice that the number of requests is what we specified in our config file and also note that each of these are going to the default services for when we don't have agents installed (requests to public networks and requests to unmonitored hosts).

Now that we have validated the script worked we can start configuring and testing our service detection rules. You can use the configuration API explorer accessible from the UI in combination with an API token with the required permissions to make these changes. Note that since these are either going to likely be external or opaque requests we will want to use the opaque and external web requests service naming rules API endpoint.

[This blog post](https://www.dynatrace.com/news/blog/new-dynatrace-api-enhances-automatic-service-detection/) has some good examples of rules you may want to review.

Especially when using combinations or rules it can take a few attempts, especially when you need to pay attention to the order of the rules. If you do need multiple attempts remember that you may need to delete your rules from previous attempts. After each change run the script again to see how your requests get grouped into services.

After a few tries we finally get the rules we need in the right order resulting in what we see below:

[[after-rules-ui.png|The UI after adding our rules]]

The process using this tool is likely much faster than it would be trying to test these in a "real" environment with real traffic.
