# Optimising Cost for Scalability of Speech Recognition Infrastructure
### Name: Ong Chun Wei
### FYP ID: CCDS25-1036
### Project Title: Optimising Cost for Scalability of Speech Recognition Infrastructure
### Supervisor: Vu Thi Ly

### Start Date: 12 Jan 2026
### End Date: 19 Oct 2026



## Overview
Automatic Speech Recognition (ASR) systems are now a key part in modern voice-driven
technologies, and increasingly deployed in cloud-native environments, where their infras-
tructure must support unpredictable workloads while maintaining availability and low
transcription latency. Conventional scaling approaches, such as Kubernetes Horizontal
Pod Autoscaling, may respond slowly to sudden increases in audio-processing requests
and often maintain a minimum number of active resources during idle periods, result-
ing in unnecessary cloud expenditure. This project explores a cost-optimised and elastic
scaling architecture for an ASR system deployed on AWS-based Kubernetes infrastruc-
ture. 

The proposed approach investigates the use of Kubernetes Event-driven Autoscaling
(KEDA) to scale ASR workers according to workload demand, through RabbitMQ and
Redis metrics. The project also considers scale-to-zero capability to reduce resource us-
age during periods without workload, configurable scaling behaviour to control scaling re-
sponsiveness, and a fail-safe mechanism to maintain service availability when the primary
autoscaling mechanism encounters abnormal conditions. Headlamp is also integrated to
provide system observability and support the monitoring of Kubernetes workloads and au-
toscaling behaviour. 

The project evaluates the feasibility and limitations of event-driven
autoscaling approaches for the ASR infrastructure, while documenting the implementa-
tion, testing, and operational considerations of the resulting scaling mechanisms. 
The work aims to improve resource utilisation and cost efficiency without compromising the
availability and responsiveness required by the transcription service.

## Video Updates

Playlist: 

[YouTube Playlist]()

## Roadmap / Milestones


## Contact
* **Email**: [ongchunwei808@gmail.com](mailto:ongchunwei808@gmail.com)
* **LinkedIn**: [https://www.linkedin.com/in/ongchunwei/](https://www.linkedin.com/in/ongchunwei/)

## References
[1] S. V. Blackley, V. D. Schubert, F. R. Goss, W. Al Assad, P. M. Garabedian, and L. Zhou. Physician use of speech recognition. Accessed: 02/08/2026. 2020. url:https://doi.org/10.1016/j.ijmedinf.2020.104178.

[2] M. T, ˘alu. Innovation in Scalability: Event-driven autoscaling in Kubernetes. Accessed: 02/08/2026. 2024. url: https://www.researchgate.net/publication/378297972_Innovation_in_Scalability_Event-driven_autoscaling_in_Kubernetes.

[3] Edmund. “Decoupled ASR System Design”. Accessed: 02/08/2026. Nanyang Technological University, 2024. url: https://dr.ntu.edu.sg/entities/publication/d11da707-3379-46cc-a79c-fddcebfcb200.

[4] Kubernetes. Horizontal Pod Autoscaling. Accessed: 02/08/2026. 2026. url: https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/.

[5] T. Mathew. 8 Hidden Costs in Kubernetes Clusters and How to Eliminate Them. Accessed: 02/08/2026. 2025. url: https://waveautoscale.com/blog/2025-12-16-8-hidden-costs-in-kubernetes-clusters-and-how-to-eliminate-them.

[6] KEDA. KEDA — KEDA Concepts. Accessed: 02/08/2026. 2026. url: https://keda.sh/docs/2.20/concepts/.

[7] Kubernetes. Vertical Pod Autoscaling. Accessed: 02/08/2026. 2026. url: https://kubernetes.io/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/.

[8] Ali Khalkhali. Scaling Kubernetes Clusters (Part 4): Cluster Autoscaler. Accessed: 02/08/2026. 2026. url: https://blog.devops.dev/scaling-kubernetes-clusters-part-4-cluster-autoscaler-2ff3e1b011af.

[9] KEDA. What is KEDA? Accessed: 02/08/2026. 2026. url: https://keda.sh/.

[10] Abhishek Gupta. Scaling Kubernetes: Intro to Kubernetes-based event-driven autoscaling (KEDA). Accessed: 02/08/2026. 2020. url: https://opensource.microsoft.com/blog/2020/05/12/scaling-kubernetes-keda-intro-kubernetes-based-event-driven-autoscaling/.

[11] KEDA. ScaledObject specification. Accessed: 02/08/2026. 2026. url: https://keda.sh/docs/2.20/reference/scaledobject-spec/.

[12] KEDA. Scalers. Accessed: 02/08/2026. 2026. url: https://keda.sh/docs/2.20/scalers/.

[13] KEDA. Admission Webhooks. Accessed: 02/08/2026. 2026. url: https://keda.sh/docs/2.20/concepts/admission-webhooks/.

[14] KEDA. Admission Webhooks. Accessed: 02/08/2026. 2026. url: https://keda.sh/docs/2.20/operate/admission-webhooks/.

[15] KEDA. KEDA Metrics Server. Accessed: 02/08/2026. 2026. url: https://keda.sh/docs/2.20/operate/metrics-server/.

[16] Imaya Kumar Jagannathan Vikram Venkataraman. Proactive autoscaling of Kubernetes workloads with KEDA using metrics ingested into Amazon Managed Servicefor Prometheus. Accessed: 02/08/2026. 2026. url: https://aws.amazon.com/blogs/mt/proactive-autoscaling-kubernetes-workloads-keda-metrics-ingested-into-aws-amp/.

[17] GeeksforGeeks. What is Message Oriented Middleware (MOM)? Accessed: 02/08/2026. 2025. url: https : / / www . geeksforgeeks . org / computernetworks/what-is-message-oriented-middleware-mom/.

[18] CloudAMQP. Part 1: RabbitMQ for beginners - What is RabbitMQ? Accessed: 02/08/2026. 2025. url: https://www.cloudamqp.com/blog/part1-rabbitmq-for-beginners-what-is-rabbitmq.html.

[19] CloudAMQP. Part 4: RabbitMQ Exchanges, routing keys and bindings. Accessed: 02/08/2026. 2026. url: https://www.cloudamqp.com/blog/part4-rabbitmq-for-beginners-exchanges-routing-keys-bindings.html.

[20] Redis. What is Redis?: An Overview. Accessed: 02/08/2026. 2026. url: https://redis.io/tutorials/what-is-redis/.

[21] Evangelos Skopelitis. Headlamp in 2025: Project Highlights. Accessed: 02/08/2026. 2026. url: https://kubernetes.io/blog/2026/01/22/headlamp-in-2025-project-highlights/.

[22] Kubernetes-Sigs. Headlamp: A Kubernetes web UI that is fully-featured, user-friendly and extensible. Accessed: 02/08/2026. 2026. url: https://github.com/kubernetes-sigs/headlamp.

[23] Google Cloud. What is Containerization? Accessed: 02/08/2026. 2026. url: https://cloud.google.com/discover/what-is-containerization.

[24] IBM. What is Containerization? Accessed: 02/08/2026. 2024. url: https://www.ibm.com/think/topics/containerization.

[25] Docker. Use containers to Build, Share and Run your applications. Accessed:02/08/2026. 2026. url: https://www.docker.com/resources/what- container/.

[26] Docker. What is Docker? Accessed: 02/08/2026. 2026. url: https://docs.docker.com/get-started/docker-overview/.

[27] AWS. What is Docker? Accessed: 02/08/2026. 2024. url: https://aws.amazon.com/docker/.

[28] IBM. What is Docker? Accessed: 02/08/2026. 2024. url: https://www.ibm.com/think/topics/docker.

[29] Kubernetes. Kubernetes Overview. Accessed: 02/08/2026. 2026. url: https://kubernetes.io/docs/concepts/overview/.

[30] Kubernetes. Kubernetes Cluster. Accessed: 02/08/2026. 2026. url: https://kubernetes.io/docs/concepts/architecture/.

[31] Redhat. Introduction to Kubernetes architecture. Accessed: 02/08/2026. 2026. url:https://www.redhat.com/en/topics/containers/kubernetes-architecture.

[32] Kubernetes. Kubernetes Components. Accessed: 02/08/2026. 2026. url: https://kubernetes.io/docs/concepts/overview/components/.

[33] Helm. Introduction to Helm. Accessed: 02/08/2026. 2026. url: https://helm.sh/docs/intro/introduction/.

[34] Martin Hickey. What’s in Helm 3? Accessed: 02/08/2026. 2019. url: https://developer.ibm.com/blogs/kubernetes-helm-3/.

[35] Kubernetes. Hello Minikube. Accessed: 02/08/2026. 2026. url: https://kubernetes.io/docs/tutorials/hello-minikube/.

[36] IBM. What is Cloud Infrastructure? Accessed: 02/08/2026. 2025. url: https ://www.ibm.com/think/topics/cloud-infrastructure.

[37] Akamai. What is Cloud Infrastructure? Accessed: 02/08/2026. n.d. url: https://www.akamai.com/glossary/what-is-cloud-infrastructure.

[38] AWS. Amazon EC2 Concepts. Accessed: 02/08/2026. 2024. url: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html.

[39] AWS. What is Amazon EKS? Accessed: 02/08/2026. 2024. url: https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html.

[40] AWS. IAM Introduction. Accessed: 02/08/2026. 2024. url: https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html.

[41] AWS. What is Amazon VPC? Accessed: 02/08/2026. 2024. url: https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html.

[42] AWS. What is Amazon EFS? Accessed: 02/08/2026. 2024. url: https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html.

[43] BMC. What is EFS? Amazon Elastic File System Explained. Accessed: 02/08/2026. 2025. url: https://www.bmc.com/blogs/aws-efs-elastic-file-system/.

[44] GeeksforGeeks. AWS Elastic Block Store (EBS). Accessed: 02/08/2026. 2026. url:https://www.geeksforgeeks.org/devops/introduction-to-aws-elastic-block-storeebs/.

[45] AWS. What is Amazon EBS? Accessed: 02/08/2026. 2024. url: https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html.

[46] AWS. What is Infrastructure as Code? Accessed: 02/08/2026. 2026. url: https://aws.amazon.com/what-is/iac/.

[47] HashiCorp. What is Terraform? Accessed: 02/08/2026. 2026. url: https://developer.hashicorp.com/terraform/intro.

[48] GeeksforGeeks. Introduction to Terraform. Accessed: 02/08/2026. 2026. url: http://geeksforgeeks.org/devops/what-is-terraform/.
