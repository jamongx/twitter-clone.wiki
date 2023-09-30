# Twitter (Clone)
Personal project, Twitter clone that is based on a microservices architecture


# Considerations
There are several considerations to ensure that the system in a microservices architecture is robust, scalable, and maintainable.

- [Design and Decoupling](design-and-decoupling)
- [Data Management](data-management)
- [Communication](communications)
- [Scalability and Performance](scalability-and-performance)
- [Deployment and Orchestration](deployment-and-orchestration)
- [Logging and Monitoring](logging-and-monitoring)
- [Security](security)
- [Reliability and Resilience](reliability-and-resilience)
- [Identify and resolve bottlenecks](identify-and-resolve-bottlenecks)

# Development Guidelines
- [Tools and Environment](tools-and-environment)
- [Development Process](development-process)
- [Java Code Style Guide](java-code-style-guide)
- [Coding principles for security](coding-principles-for-security)
- [Logging Style](logging-style)
- [Testing Methodologies](testing-methodologies)
- [Documentation](documentation)
- [Performance and Optimization](performance-and-optimization)
- [Code Reviews and Feedback](code-reviews-and-feedback)
- [Version Control Rules](version-control-rules)

# System Design
High level design and architecture of the system.

- [Requirements](requirement)
- [Back of the envelope estimation](back-of-the-envelope-estimation)
- [Technical stack](technical-stack)
- [High-level design](high-level-design)
- [Data model design](data-model-design)
- [API design (External communication)](api-design)
- [Inter-service communication](inter-service-communication)
- [Detailed design](detailed-design)

# Build CI/CD pipeline
Build CI/CD pipeline on AWS, using Ansible, Jenkins, GitHub, Docker, Kubernetes and SonarQube.
This includes required software, environment variable settings, database configurations, etc.

- [Basic Preparations](basic-preparations)
- [Create a Linux EC2 Instance](create-a-linux-ec2-instance)
- [Install Jenkins](install-jenkins)
- [Install SonarQube](install-sonarqube)
- [Install Docker](install-docker)
- [Install Ansible](install-ansible)
- [Install Kubernetes](install-kubernetes)
- [Integrate Jenkins with SonarQube](integrate-jenkins-sonarqube)
- [Integrate Jenkins with Git](integrate-jenkins-git)
- [Integrate Jenkins with Maven](integrate-jenkins-maven)
- [Integrate Docker with Ansible](integrate-docker-with-ansible)
- [Integrate Ansible with Jenkins](integrate-ansible-with-jenkins)
- [Create Cluster and Nodes on AWS](create-cluster-and-nodes-on-aws)
- [Create Dockerfile for a sample spring boot project](create-dockerfile-for-a-sample-spring-boot-project)
- [Create an ansible playbook for build and push](create-an-ansible-playbook-for-build-and-push)
- [Integrate Kubernetes with Ansible](integrate-kubernetes-with-ansible)
- [Create manifesto files for kubernetes](create-manifesto-files-for-kubernetes)
- [Create an ansible playbook for deploy and service](create-an-ansible-playbook-for-deploy-and-service)
- [Create Jenkins CI Project](create-jenkins-ci-project)
- [Create Jenkins CD Project](create-jenkins-cd-project)


# Development Plan
- Develop the services including database schemas, API endpoints, and class diagrams according to the plan.


## Phase 1
- [Gateway Service](gateway-service)
- [Service Discovery](service-discovery)
- [Logging Service](logging-service)
- [Config Service](config-service)
- [User Service](user-service)


## Phase 2
- [Tweet Service](tweet-service)
- [Media Service](media-service)
- [Timeline Service](timeline-service)
- [Notification Service](notification-service)
- [Search Service](search-service)
- [Message Service](message-service)
- [Ranking Service](ranking-service)
- [Analytics Service](analytic-service)


# Test Plan
- [Specifies the testing strategy and individual test cases](test-plan)


# References
- [System Design Interview - An Insider’s Guide](https://www.amazon.ca/System-Design-Interview-insiders-Second/dp/B08CMF2CQF)
- [Karan Pratap Singh - System Design (2022)](https://www.karanpratapsingh.com/courses/system-design/twitter)
- [Microservices Logging, A Practical Guide to Logging in Microservices](https://signoz.io/blog/microservices-logging/)
- [Jenkins CI/CD Pipeline - SonarQube, Docker, GitHub Webhooks on AWS](jenkins-cicd-pipeline-sonarqube-docker-github-webhooks-on-aws)
- [history](history-20230919)
- [DevOps Project 1 - CI/CD with Git Jenkins Ansible Kubernetes](https://www.udemy.com/share/1023P43@oXpZmqd_5wS8scWX1gp8ErZAkNTsUIcsjFrO77eyfxghZXSK3gG-ykL96zwcYxla/)
- [SonarQube Integration with Jenkins](https://youtu.be/wn9wWYAShag?si=7wDA1_Z6yuNcRd3F)
