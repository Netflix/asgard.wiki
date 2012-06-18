# REST API

# General

## Get JSON or XML data about cloud structures from Asgard
All of the "list" and "show" URLs can take a .json or .xml suffix to the end of the URL.
* Instance list:
    * [[http://asgardprod/us-east-1/instance/list.json]]
    * [[http://asgardprod/us-east-1/instance/list.xml]]
* Instances of one application:
    * [[http://asgardprod/us-east-1/instance/list/api.json]]
    * [[http://asgardprod/us-east-1/instance/list/api.xml]]
* Instance details:
    * [[http://asgardprod/us-east-1/instance/show/i-487f3725.json]]
    * [[http://asgardprod/us-east-1/instance/show/i-487f3725.xml]]
* Autoscaling group details:
    * [[http://asgardprod/us-east-1/autoScaling/show/camelot.json]]
    * [[http://asgardprod/us-east-1/autoScaling/show/camelot.xml]]
* Cluster details:
    * [[http://asgardprod/us-east-1/cluster/show/helloworld-example.json]]
    * [[http://asgardprod/us-east-1/cluster/show/helloworld-example.xml]]

## Determine if a cloud object exists, such as an auto scaling group or an AMI, programmatically
Do an HTTP GET request for the JSON data for the object. Ignore the response body. Check the response HTTP status code. 200 means the object exists. 404 means the object does not exist. 
* Example ASG URL: http://asgardprod/us-east-1/autoScaling/show/helloworld-example.json
* Example AMI URL: http://asgardprod/us-east-1/image/show/ami-a8fe0ec1.json 
```curl -sL -w "%{http_code}" http://asgardprod/us-east-1/autoScaling/show/helloworld-example.json -o /dev/null```

## List all the regions and accounts in JSON
[[http://asgardprod/region/list.json]]

# Applications

## List all the applications in production in JSON
[[http://asgardprod/application/list.json]]

## List all the auto scaling groups of an application like videometadata in test
* HTML: [[http://asgardprod/application/show/videometadata]]
* JSON: [[http://asgardprod/application/show/videometadata.json]]

## List all the production instances of an application like helloworld
* HTML: [[http://asgardprod/us-east-1/instance/list/helloworld]]
* JSON: [[http://asgardprod/us-east-1/instance/list/helloworld.json]]

# Clusters and Auto Scaling Groups

## List all the instances in a cluster
* HTML: [[http://asgardprod/us-east-1/cluster/show/helloworld-debug]]
* JSON: [[http://asgardprod/us-east-1/cluster/show/helloworld-debug.json]]

## Get the public DNS name of a random instance in a given cluster
[[http://asgardprod/us-east-1/cluster/anyInstance/helloworld-example?field=publicDnsName]]

## Get the public DNS name of a random instance in a given auto scaling group
[[http://asgardprod/us-east-1/autoScaling/anyInstance/helloworld-example?field=publicDnsName]]

## Replace an instance in an ASG in one specific zone when the service is also running in other zones, programmatically
* Get the list of instances within an auto scaling group in JSON or XML like this:
    * [[http://asgardprod/us-east-1/autoScaling/show/helloworld-example.json]]
    * [[http://asgardprod/us-east-1/autoScaling/show/helloworld-example.xml]]
* Get data from one of those endpoints, choose an instance with the targeted availabilityZone such as us-east-1d, record the targeted instance's instanceId such as i-adf91fc3
* Terminate the instance using a POST request
    * Endpoint: `http://asgardprod/us-east-1/instance/terminate`
    * POST data: `instanceId=i-adf91fc3`
* Command line example:
    * ```curl -d "instanceId=i-adf91fc3" http://asgardprod/us-east-1/instance/terminate```

## Change the size of an ASG programmatically
Let's say the ASG is helloworld-example-v000 and the new size you want is 4.
```curl -d "name=helloworld-example-v000&minAndMaxSize=4" http://asgardprod/us-east-1/cluster/resize```

## Start a rolling push of an AMI into an existing auto scaling group, programmatically

```curl -d "name=helloworld-testeng&appName=helloworld&imageId=ami-dc9169b5&instanceType=m2.2xlarge&keyName=nf-test-keypair-a&selectedSecurityGroups=helloworld&selectedSecurityGroups=helloworld-frontend&kernelId=&ramdiskId=&relaunchCount=1&concurrentRelaunches=1&newestFirst=false&checkHealth=on&afterBootWait=30" http://asgardprod/us-east-1/push/startRolling```

Change those values based on what you would use in the rolling push graphical user interface http://asgardprod/us-east-1/push/editRolling/helloworld-testeng

## Create the next ASG in an existing cluster such as helloworld-example
```curl -d "name=helloworld-example&imageId=ami-40788629&trafficAllowed=true&checkHealth=true" http://asgardprod/us-east-1/cluster/createNextGroup```

## Create an ASG named helloworld-integrationtest-US-A, in three AZs, with two security groups, with image ami-3178b958, programmatically
```curl -d "appName=helloworld&stack=integrationtest&detail=US-A&min=0&desiredCapacity=0&max=0&defaultCooldown=10&healthCheckType=EC2&healthCheckGracePeriod=600&selectedZones=us-east-1a&selectedZones=us-east-1c&selectedZones=us-east-1d&azRebalance=enabled&imageId=ami-3178b958&keyName=nf-test-keypair-a&selectedSecurityGroups=helloworld&selectedSecurityGroups=helloworld-frontend&instanceType=m1.large" http://asgardprod/us-east-1/autoScaling/save```

## Change the state of an ASG programmatically
There are no intelligent defaults for this operation, so for now you'll need to specify each property that already exists as well as the ones that you want to change, such as the selected zones.
```curl -d "name=helloworld-nactest&launchConfiguration=helloworld-nactest-20110716221107&min=1&desiredCapacity=1&max=1&defaultCooldown=10&healthCheckType=EC2&healthCheckGracePeriod=600&selectedZones=us-west-1a&selectedZones=us-west-1c&azRebalance=enabled&launch=enabled&terminate=enabled&addToLoadBalancer=enabled" http://asgardprod/us-west-1/autoScaling/update```
## Disable traffic on an ASG programmatically
```curl -d "name=helloworld-example-v004" http://asgardprod/us-east-1/cluster/deactivate```

## Delete an ASG programmatically
```curl -d "name=helloworld-integrationtest" http://asgardprod/us-east-1/cluster/delete```
That will do a 302 redirect to a long-running task to terminated instances, wait for auto scaling activities to cease, then delete the ASG and its Launch Configurations.

# Images, Volumes, Snapshots

## Delete an AMI programmatically
```curl -d "id=ami-ffa6f1ba&ticket=" http://asgardprod/us-east-1/image/delete```

## Delete an EBS volume programmatically
```curl -d "volumeId=vol-7de39216&ticket=" http://asgardprod/us-east-1/volume/delete```

## Delete an EBS snapshot programmatically
```curl -d "snapshotId=snap-65ed8d04&ticket=" http://asgardprod/us-east-1/snapshot/delete```

# Launch orphaned instance
## Launch a temporary instance of an AMI without an Auto Scaling Group
```curl -d 'owner=jsmith&pricing=ondemand&imageId=ami-b75d92de&zone=us-east-1d&instanceType=m1.large&selectedGroups=helloworld&selectedGroups=helloworld-frontend' http://asgardprod/us-east-1/image/launch.json```


# Find Instances By Property
## Find all the instances for a given set of private IP addresses
* (HTML) [[http://asgardprod/us-east-1/instance/find?by=ipAddr&value=10.192.112.211,10.104.123.253,10.117.22.180,10.125.43.6,10.125.50.124,10.127.149.118,10.194.213.187,10.217.7.212]]
* (XML) [[http://asgardprod/us-east-1/instance/find.xml?by=ipAddr&value=10.192.112.211,10.104.123.253,10.117.22.180,10.125.43.6,10.125.50.124,10.127.149.118,10.194.213.187,10.217.7.212]]
* (JSON) [[http://asgardprod/us-east-1/instance/find.json?by=ipAddr&value=10.192.112.211,10.104.123.253,10.117.22.180,10.125.43.6,10.125.50.124,10.127.149.118,10.194.213.187,10.217.7.212]]

## Find all the instances for a given set of instance IDs
* (HTML) [[http://asgardprod/us-east-1/instance/find?by=instanceId&value=i-a1aa23c0,i-cfad24ae,i-ddad24bc]]

# Discovery
Discovery is a Netflix infrastructure service that has not yet been open sourced as of June 2012. Discovery is an optional dependency of Asgard.

## Deactivate a single instance in Discovery
```curl -d "appName=helloworld&instanceId=i-2df4eb4e&ticket=" http://asgardprod/us-east-1/instance/takeOutOfService```

## Activate a single instance in Discovery
```curl -d "appName=helloworld&instanceId=i-2df4eb4e&ticket=" http://asgardprod/us-east-1/instance/putInService```

## Get the Discovery status of an instance
```curl --silent "http://asgardprod/us-east-1/instance/diagnose/i-f09ff692.json" | egrep '"status":' | cut -d\" -f4```

## Get the health check result of an instance
```curl --silent "http://asgardprod/us-east-1/instance/diagnose/i-f09ff692.json" | egrep '"healthCheck":' | cut -d\" -f4```

# Bakery
The Bakery is a Netflix infrastructure service for creating AMIs. It has not yet been open sourced as of June 2012. The Bakery adds metadata to AMIs it creates. Asgard consumes that metadata when possible.

## Check what versions of an application are deployed on the instances in an auto scaling group
If your AMI was created with the Bakery then Asgard will get version info from the appversion tag on the AMI. The version info is displayed on the instance list for an auto scaling group such as [[http://asgardprod/us-east-1/autoScaling/show/helloworld-example]]
