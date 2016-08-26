#### There are two prerequisites:

## YARN ResourceManager scheduler type
* `yarn.resourcemanager.scheduler.class` must be set to `org.apache.hadoop.yarn.server.resourcemanager.scheduler.fair.FairScheduler`  
* You can set this in Sahara node-group template, in `yarn-site.xml`, or with `-D` option when manually starting ResourceManager process

## Number of worker nodes
* Due to Fair Scheduler limitations, you must have more than one (1) worker node  
* If you need to add another worker, just use "Scale Cluster" feature of Sahara