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
- [Documentation and Governance](documentation-and-governance)
- [Reliability and Resilience](reliability-and-resilience)
- [Identify and resolve bottlenecks](identify-and-resolve-bottlenecks)

# Development Guidelines
- [Tools and Environment](tools-and-environment)
- [Development Process](development-process)
- [Coding principles for security](coding-principles-for-security)
- [Coding Style](coding-style)
- [Logging Style](logging-style)
- [Testing Methodologies](testing-methodologies)
- [Documentation](documentation)
- [Performance and Optimization](performance-and-optimization)
- [Code Reviews and Feedback](code-reviews-and-feedback)
- [Version Control Rules](version-control-rules)

# Development Guidelines
- [Java Code Style Guide](java-code-style-guide)
- [Submitting Changes](submitting-changes)
- [Branching Strategy](branching-strategy)
- [Code Reviews](code-reviews)
- [Issue Tracking](issue-tracking)
- [Testing](testing)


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
- [Install Jenkins](install-jenkins)
- [Install SonarQube](install-sonarqube)
- [Install Ansible](install-ansible)
- [Install Docker](install-docker)
- [Install Kubernetes](install-kubernetes)
- [Integrate Jenkins with Git](integrate-jenkins-git)
- [Integrate Jenkins with Maven](integrate-jenkins-maven)
- [Integrate Jenkins with SonarQube](integrate-jenkins-sonarqube)
- [Create Jenkins item](create-jenkins-item)
- [Write Ansible Playbook](write-ansible-playbook)
- [Write Dockerfile](write-dockerfile)
- [Write Kubernetes YAML Files](write-kubernetes-yaml-files)
- [Configure Jenkins Pipeline](config-jenkins-pipeline)
- [Run Tests](run-tests)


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

# History
- [2023-09-19, Jenkins CI/CD Pipeline - SonarQube, Docker, GitHub Webhooks on AWS](history-20230919)
