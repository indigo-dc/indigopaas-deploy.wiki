The deployment workflow is sketched in the following diagram:

![Deployment schema](https://github.com/indigo-dc/indigopaas-deploy/blob/master/ansible/doc/images/paas_deployment_schema.png)

Almost all the components can be deployed behind a reverse proxy and have a private IP.
The recommended resources (core, ram) for each service are reported in the following table along with the networking requirements and the service ports.

| Component                                    | RAM  | vCPU | Service Ports         | Network       
|----------------------------------------------|------|------|-----------------------|---------------
| Proxy server                                 | 2 GB | 1    | 443, 8080         | public IP,private IP  
| Identity and Access Manager (IAM)            | 4 GB | 2    | 443               | public IP     
| Infrastructure Manager (IM)                  | 4 GB | 2    | 8800              | private IP    |
| Change Management Database (CMDB) <br>  Cloud Provider Ranker (CPR)       | 4 GB | 2    | 443, 8080, 8081   | private IP    |
| Service Level Agreement Manager (SLAM)       | 2 GB | 1    | 8443, 443         | public IP     |
| PaaS Orchestrator                            | 4 GB | 2    | 44                | private IP    |
| Dashboard                                    | 4 GB | 2    | 443                | public IP     |


