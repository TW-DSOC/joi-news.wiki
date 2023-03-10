The exercise is to help you master basic SRE skills and prepare for onboarding projects. You will need to learn on your own to master the suggested knowledge and tools, including container, cloud, infrastructure as code and CI/CD. Lastly there is a demonstration exercise for you to verify what you have mastered with regards to SRE.

## Stories

### Story1: Setup Local Development
Provide Dev with automation scripts so they can spin up a local development environment quickly and easily

Dev can start the local front-end and database for end-to-end testing.
The tools are not limited, and containers/virtual machines can be used to deploy the local environment.

## Story2：provision cloud environment
Create a cloud environment (using AWS) according to the infra architecture diagram, so that applications can be deployed on the cloud and provided to users.

1) Pay attention to the network requirements in the infra architecture diagram
2) Pay attention to the security settings, do not expose the service to the public network
3) Any IaC tool can be used, terraform is recommended

## Story3：setup pipelines

Build pipelines so that the latest application changes can be quickly integrated and deployed to the cloud.

Any CICD tool can be used, such as Jenkins, GoCD, Github Actions


## Infra Diagram
<img width="704" alt="image" src="https://user-images.githubusercontent.com/105691488/224291818-79aca2c6-f105-4bb7-b2e3-c634b08ddc4f.png">






