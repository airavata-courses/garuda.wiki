# Test Plan 

To understand the performance of the client application leveraging Custos, we are performing soak test, stress test and fault tolerance test.

## Setup Configuration


|![rancher-dashboard](https://user-images.githubusercontent.com/12892226/167050975-430e9d17-2212-49ed-b288-fc85cd8c5ec7.png)|
|:--:|
|<b>Fig - Rancher Dashboard</b>|

The cluster contains 3 nodes:
<ul>
<li>Master - m1.medium. The instance has 6 cores and 16GB RAM and 60GB storage
<li>Workerone- m1.medium. The instance has 6 cores and 16GB RAM and 60GB storage
<li>Workertwo - m1.medium. The instance has 6 cores and 16GB RAM and 60GB storage
</ul>

|![rancher-nodes](https://user-images.githubusercontent.com/12892226/167051333-cc658861-970f-4209-af32-c35908ea5214.png)|
|:--:|
|<b>Fig - Cluster Nodes</b>|

Memory Allocated for each application

|![Screenshot from 2022-05-05 21-06-35](https://user-images.githubusercontent.com/22592212/167055660-97d86461-a430-4d6e-aefc-6af5860896e1.png)|
|:--:|
|<b>Fig - Kubernetes services</b>|

## Soak Testing
Soak testing is to stress the system over time simulating a typical system which runs for a long time. Many flaws in the design like memory leak, storage running out, network bottleneck. While soak test is running we are recording response status, ie. correctness of the response and the consistency of the response time.

By performing soak test we are hoping to find if the system degrade over time under heavy load.
The most 2 common functionality of our application are registering a user and adding user to a group. Hence we performed soak test for ~8 hours to register 10000 users and adding these 10000 users to a group.

|![Screenshot from 2022-05-05 16-58-20](https://user-images.githubusercontent.com/22592212/167024497-190c0f07-047e-4f73-ab42-4d19c4d5c13d.png)|
|:--:|
|<b>Fig - Soak testing report</b>|

### Results
We observed that all 20000 API request were successful. However, we observed some inconsistency over time.

Here you can observe that some API request took more than 1500 ms. As the response time of the APIs are distributed we can say that consistent response time is not maintained.

|![Screenshot from 2022-05-05 16-10-15](https://user-images.githubusercontent.com/22592212/167017581-c5ed4d20-3f50-4e72-9b2c-b10ef80f8b09.png)|
|:--:|
|<b>Fig - Response time overview</b>|

We also noticed that the response time for different API is different. Here we can observe posting the user to a group is taking longer than registering a user. 

|![Screenshot from 2022-05-05 16-14-46](https://user-images.githubusercontent.com/22592212/167018992-28341076-9f77-441a-94e6-ee2e033a5adb.png)|
|:--:|
|<b>Fig - Response time distribution</b>|

### Mitigation

To mitigate these issue, a possible plan is to increase minimum pods for group management services. This could help in achieving similar response time for both user management service and group management services.

## Stress Testing
To gauge the limit of the system, we are planning to generate load such that the system breaks or starts to show signs of consistent failures

We are planning to increase the load by the order of magnitude of 10 users. To begin with we'll start with 1000 and then increment it to 10000.. and so forth.

While the system is under generated stress, we are recording the status code and response time. Ideally, even under stress we should see a consistent response time with low failure rate. Once we have established the upper limit of our system, we can allocate resource and plan according to the observed traffic.

### Result

We started with 3000 users on the system, upon testing we realised that we have already hit the upper limit as 60% of the request failed.

Report for 3000 concurrent user running the application

|![Screenshot from 2022-05-05 21-57-46](https://user-images.githubusercontent.com/22592212/167054511-4b480c18-0ffb-40bc-bc2c-4aab94df8e75.png)|
|:--:|
|<b>Fig - Stress Test Report for 3000 users</b>|

|![Screenshot from 2022-05-05 21-58-40](https://user-images.githubusercontent.com/22592212/167054522-950f47c8-49f0-4986-bb75-a016dfaa77ef.png)|
|:--:|
|<b>Fig - Stress test statistics</b>|

|![Screenshot from 2022-05-05 21-58-04](https://user-images.githubusercontent.com/22592212/167054528-6a9dda1d-25e1-4cb0-8f5c-5119a77f4638.png)|
|:--:|
|<b>Fig - Response time overview</b>|

We decremented the user count to 1000 user to find the max users which our application can support. But as you can see below, even with 1000 concurrent user the application couldn't handle the load. The failure rate of the application API was around 54%

Report for 1000 concurrent user running the application

|![Screenshot from 2022-05-05 21-52-27](https://user-images.githubusercontent.com/22592212/167054231-fba1eb2d-0954-4b29-93f9-5103a5de5e85.png)|
|:--:|
|<b>Fig - Stress test report for 1000 users</b>|

|![Screenshot from 2022-05-05 21-52-53](https://user-images.githubusercontent.com/22592212/167054245-90720814-aa4c-4b02-8d06-34f0fa1bac3e.png)|
|:--:|
|<b>Fig - Stress test statistics</b>|

|![Screenshot from 2022-05-05 21-53-32](https://user-images.githubusercontent.com/22592212/167054248-421a111e-68f1-4ccc-bab3-4d5961af3acb.png)|
|:--:|
|<b>Fig - Response time overview</b>|

Lastly, we tried to reduce the load as low as 50 user and yet the system was reporting 8% of API failure.

|![Screenshot from 2022-05-05 22-19-34](https://user-images.githubusercontent.com/22592212/167056034-34a31762-f323-4eed-b283-5a2bedcecb64.png)|
|:--:|
|<b>Fig - Stress testing report for 50 users</b>|

|![Screenshot from 2022-05-05 22-20-37](https://user-images.githubusercontent.com/22592212/167056153-f5ba787b-2573-433a-b9d8-84f42488f988.png)|
|:--:|
|<b>Fig - Stress test statistics</b>|

|![Screenshot from 2022-05-05 22-20-10](https://user-images.githubusercontent.com/22592212/167056107-89b4e2a2-c2b5-4496-8020-d3ce0449c2e1.png)|
|:--:|
|<b>Fig - Response time overview</b>|

### Mitigation

We observed that there is no horizontal pod scaling configured for the services. Hence all the pods are not scaling according to the load. If there was horizontal pod scaling enabled, kubernetes would have scaled individual pods of the instance which is causing bottleneck.

Here below you can see that user-profile and iam-admin core services are creating the bottleneck yet the number of pods remain the same.

|![Screenshot from 2022-05-05 21-00-16](https://user-images.githubusercontent.com/22592212/167057522-1ae7bce4-6a7b-49e9-baea-15d9165343f1.png)|
|:--:|
|<b>Fig - Memory bottleneck</b>|

## Fault Tolerance Testing

To test if the services are working even if a instance/pod is down, we manually injected failure in the deployment. We noticed that system was able to recover from the failure immediately and the performance were similar to the state before injecting failure.

Here you can see, upon deletion of a pod, deployment is configure to create new instance and add it to the service.
 
|![Screenshot from 2022-05-05 22-52-21](https://user-images.githubusercontent.com/22592212/167059605-64926a3c-b0dc-49ef-9f80-aae5b19231ce.png)|
|:--:|
|<b>Fig - Fault tolerance report</b>|
