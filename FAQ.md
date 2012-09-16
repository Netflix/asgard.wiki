## How can I see a short list of ASGs, ELBs, instances, security groups, or clusters, filtered by a single application name?

On the application list screen, click the icon for the ASGs or instances associated with your application. Notice that if your application is called "helloworld" the URLs are 
* http://asgard/us-east-1/autoScaling/list/helloworld
* http://asgard/us-east-1/instance/list/helloworld
That same URL pattern be applied to other list URLs such as
* http://asgard/us-east-1/loadBalancer/list/helloworld
* http://asgard/us-east-1/security/list/helloworld
* http://asgard/us-east-1/cluster/list/helloworld
and other object types that have applications associated with them.