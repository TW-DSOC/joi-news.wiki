The exercise is to help you master basic SRE skills and prepare for onboarding projects. You will need to learn on your own to master the suggested knowledge and tools, including container, cloud, infrastructure as code and CI/CD. Lastly there is a demonstration exercise for you to verify what you have mastered with regards to SRE.

## Learning Path

Follow along with the learning path to learn on your own. You can start with the suitable stage that is applicable to you.

  | Fundation Stage | Primary Stage | Intermediate Stage
-- | -- | -- | --
First Stage | Second Stage | Third Stage | Fourth Stage | First Stage | Second Stage | Third Stage | Fourth Stage | First Stage | Second Stage | Third Stage | Fourth Stage
Objective | Build the basic work environment | Deploy to the aws environment | Build your own working copy | Build a complete runtime environment in the local virtualization environment | Build a complete runtime environment in aws | Build the complete ci/cd deployment process on github | Replace the tools used | Build a publishing system based on multiple environments | Infra optimization | App optimization | Arch optimization | Systematization
Require Knowledge | dockerdocker-composeshell | awsec2terraformkubectl | gitgithub actionsdocker hubdockerfile | vagrantvirtual boxlinuxk*skustom | vpc/subnetigw/ngwacl/sgec2/sshk8s | github actionsauto/ACTIONs | gitlabcloudformationgit ecrhelmpacker | git branch/PRmonitorfeature toggle/release | IaaSnetworkingmulti-azbastionASGELB | docker best practice12 factorsAPMloggingmonitorappsec | HA/ft/dralertingk8s hpa/RBACPaaSauditclean agent | XaCIRPSLI/SLOError budgetToil budgetCapacity planning
Recommend Course | https://learndocker.online/https://dockerlabs.collabnix.com/ | https://kubernetes.io/docs/tutorials/https://learn.hashicorp.com/collections/terraform/certification-associate-tutorials | https://www.atlassian.com/git |   |   | https://github.com/toc-lib/OFC/blob/master/auto-ACTION-scripts.md |   |   |   | https://github.com/toc-lib/OFC/blob/master/Application-Supported-Monitoring.md |   | https://github.com/toc-lib/toc-best-devops-sre-practicehttps://aws.amazon.com/architecture/well-architected/https://sre.google/books/
Recommend Examination |   |   |   | CCNARHCE | AWS SysOps Administrator - Associate |   |   |   | AWS Solutions Architect - AssociateCCNP |   | Certified Kubernetes Administrator | AWS Solutions Architect - Professional
Simulation exercise | https://labs.play-with-docker.com/ | https://play.sentinelproject.io/https://training.play-with-kubernetes.com/kubernetes-workshop/https://labs.play-with-k8s.com/https://kubernetes.io/docs/tutorials/kubernetes-basics/create-cluster/cluster-interactive/ | https://play.sentinelproject.io/https://training.play-with-kubernetes.com/kubernetes-workshop/https://labs.play-with-k8s.com/https://kubernetes.io/docs/tutorials/kubernetes-basics/create-cluster/cluster-interactive/ |   |   |   |   |   |   |   |   |  
Acceptance of learning results | - Can deploy the local working environment according to the document- Understand basic concepts and operations of docker- Understand the structure of the code base- Understand the function of relevant scripts | - Can deploy an online work environment according to the document- Understand aws services and basic concepts, vpc/subnet/ec2/sg- Simple kubectl command | - fork the code base into your own account- Post an image to your own docker hub on github action- Basic git operations- github action basic concept and use- Basic concepts of dockerfile- docker hub functions | - The running environment can be fully deployed in the local virtual environment- Understand basic concepts and operations of VMS- Understand the basic commands of the linux operating system- Can build a basic k8s environment in a virtual machine- Can deploy applications in k8s--------Networks, operating systems, languages, applications, toolsPackage management, build, containerization | - Manual deployment of a complete environment in AWS- What are the requirements for the ec2 service to provide external services- Able to build a full K8s environment on top of ec2 | - The ability to automate the building of a complete infrastructure environment using github action- Can automate service deployment using github action | - Build infrastructure and run environment that can be automated in gitlab- Completed code base split, infra and App- Complete the replacement of the tools used- Build your own AMI | - Support for multi-environment based publishing and control in ci/cd- Necessary monitoring- Function-based publishing and control in different environments | - Replace the infrastructure services required by the business with the services of the service provider- Reasonable network architecture design- Reasonable security control and login- Automatic scaling at the infrastructure level | - A reasonable and secure application running environment- Livestock mode- No strong dependence on the underlying environment- Centralized log management- Effective classification monitoring interface- Trackable service running status | - Use the service provider's business dependency service- No strongly coupled services- An environment that facilitates Dr- High availability design- There are security related audits | - Extreme coding- Do as little physical work as possible- Service-based status monitoring- Development control based on business running state- Complete event response mechanism- Reasonable capacity planning and planning


## Exercise

### Stories

#### Story1: Setup Local Development
Provide Dev with automation scripts so they can spin up a local development environment quickly and easily

Dev can start the local front-end and database for end-to-end testing.
The tools are not limited, and containers/virtual machines can be used to deploy the local environment.

#### Story2：provision cloud environment
Create a cloud environment (using AWS) according to the infra architecture diagram, so that applications can be deployed on the cloud and provided to users.

1) Pay attention to the network requirements in the infra architecture diagram
2) Pay attention to the security settings, do not expose the service to the public network
3) Any IaC tool can be used, terraform is recommended

#### Story3：setup pipelines

Build pipelines so that the latest application changes can be quickly integrated and deployed to the cloud.

Any CICD tool can be used, such as Jenkins, GoCD, Github Actions


### Infra Diagram
<img width="704" alt="image" src="https://user-images.githubusercontent.com/105691488/224291818-79aca2c6-f105-4bb7-b2e3-c634b08ddc4f.png">


## Appendix - Skill Assessment

Skill | Expectation level
-- | --
Infrastructure as code | Ability to analyze, implement code used to manage IaaS and related dynamic infrastructure. Master at least one kind of IaC tools, able to refine existing infra code and use code to manage cloud resources. Able to troubleshoot on cloud.
Pipeline design and automation | Ability to analyze, implement and troubleshoot CI and CD systems, source code and artefact repositories
Cloud | Ability to analyze, provision, troubleshoot, and maintain systems for managing infrastructure on cloud
Deployment automation | Ability to pair with developers to implement processes to package and deploy application, including build tools packaging containers and mobile.
Securing infrastructure | Ability to design and implement infrastructure which exhibits good security properties. Able to provision security services in order in order to, for example secure data at rest and in transit.
Systems administration | Ability to provision, maintain and troubleshoot one or more distribution of Linux. Includes package management, configuration management tools, shells.
Container | Ability to pack artifacts and deploy application using container. Able to explain the basic thoery of container and resolve issues.






