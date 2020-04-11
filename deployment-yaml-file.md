* The service yaml and deployment yaml are in one yaml file called `deployment.yml` separated by the three dashes `---` which indicate new yaml file

## Service yaml
* `kind: Service`<br />
   Specifies this is a service yaml file
*  `springboot-service`<br />
    This is the name of the kubernetes service displayed with `kubectl get services`
* `springbootapp`<br />
   This is the app selector name used to find the corresponding app name in the deployment yaml section.  It will associate the service with that app.  In this case it is associated with with an app that will 5 pods running the image `nuttyoctopus/kubernetes_spring-boot` on port 8080 with the container
* `port:8081` is the port we use to access our app thru the url `localhost:8081/hello`
![](images/service-yml.png)

## deployment yaml
* `kind: Deployment`<br />
   Specifies this is a deployment yaml
* `springboot-deployment` is the name of this deployment and can be seen with the command `kubectl get deployment`
* `replicas 5` will create 5 pods running our spring-boot 
image `nuttyoctopus/kubernetes_spring-boot`
* `image: nuttyoctopus/kubernetes_spring-boot` is the docker image inserted into each container.
* If it can't find the image locally it will look for it out on docker hub

![](images/deployment-yml.png)