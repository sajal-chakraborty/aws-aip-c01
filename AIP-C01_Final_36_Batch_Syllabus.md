# AWS Certified Generative AI Developer -- Professional (AIP-C01)

## Final 36-Batch Study Syllabus

**Status:** Final\
**Batch count:** 36\
**Certification:** AWS Certified Generative AI Developer -- Professional
(AIP-C01)

This syllabus preserves the agreed B01--B36 structure and explicitly
includes both Generative AI services and the supporting AWS services
needed to build, integrate, secure, deploy, operate, optimize, test, and
troubleshoot production GenAI solutions.

The official AWS AIP-C01 exam guide and its in-scope services list are
the source of truth for exam coverage. The 36 batches are a custom study
structure, not official AWS exam domains.

------------------------------------------------------------------------

## Section 1 --- Foundation Models & Data

**B01--B13 \| 13 batches**

  -----------------------------------------------------------------------
  Batch                   Topic                   Coverage
  ----------------------- ----------------------- -----------------------
  B01                     GenAI Solution          GenAI architecture
                          Architecture            patterns, AWS
                                                  Well-Architected,
                                                  solution design,
                                                  serverless and
                                                  container
                                                  architectures, API
                                                  Gateway, Lambda, EC2,
                                                  ECS, EKS, Fargate, VPC,
                                                  S3

  B02                     Foundation Model        FM types, model
                          Selection               capabilities, selection
                                                  criteria, Bedrock model
                                                  catalogue, SageMaker
                                                  AI, latency,
                                                  throughput, cost,
                                                  context window,
                                                  multimodal capabilities

  B03                     FM Integration Patterns InvokeModel, Converse,
                          and Bedrock APIs        streaming, asynchronous
                                                  inference, token
                                                  counting, guardrail
                                                  APIs, SDKs, CLI, IAM
                                                  permissions, API
                                                  integration

  B04                     Model Customization and Fine-tuning, continued
                          Lifecycle               pre-training, model
                                                  evaluation, model
                                                  deployment, SageMaker
                                                  AI, model registry,
                                                  inference endpoints,
                                                  lifecycle management

  B05                     Data Preparation for    Data ingestion,
                          GenAI                   cleaning,
                                                  transformation, S3,
                                                  Glue, Athena, Kinesis,
                                                  MSK, data quality,
                                                  metadata, document
                                                  processing

  B06                     Multimodal Data         Text, images, audio,
                          Processing              video, Textract,
                                                  Rekognition,
                                                  Transcribe, Comprehend,
                                                  multimodal models and
                                                  pipelines

  B07                     Embeddings and Vector   Embedding models,
                          Fundamentals            similarity metrics,
                                                  vector dimensions,
                                                  normalization, semantic
                                                  search, chunking and
                                                  embedding optimization

  B08                     Vector Database         OpenSearch, Aurora
                          Architecture            PostgreSQL/pgvector,
                                                  DynamoDB, Neptune,
                                                  ElastiCache, vector
                                                  indexing, metadata
                                                  filtering, storage and
                                                  retrieval trade-offs

  B09                     RAG Architecture        RAG components,
                                                  ingestion, retrieval,
                                                  generation, S3,
                                                  Knowledge Bases, vector
                                                  stores, API Gateway and
                                                  Lambda integration

  B10                     Advanced RAG            Hybrid search,
                                                  reranking, query
                                                  transformation,
                                                  metadata filtering,
                                                  contextual retrieval,
                                                  retrieval optimization
                                                  and evaluation

  B11                     Amazon Bedrock          Data sources,
                          Knowledge Bases         ingestion,
                                                  synchronization,
                                                  Retrieve,
                                                  RetrieveAndGenerate,
                                                  vector stores,
                                                  permissions and
                                                  Knowledge Bases
                                                  architecture

  B12                     Prompt Engineering and  Prompt patterns, system
                          Management              prompts, few-shot
                                                  prompting, structured
                                                  outputs, Prompt
                                                  Management, Prompt
                                                  Flows, inference
                                                  parameters

  B13                     Context Engineering     Context windows,
                                                  context selection,
                                                  compression, memory,
                                                  grounding, context
                                                  assembly, token
                                                  management and
                                                  conversation history
  -----------------------------------------------------------------------

## Section 2 --- GenAI Implementation & Integration

**B14--B24 \| 11 batches**

  -----------------------------------------------------------------------
  Batch                   Topic                   Coverage
  ----------------------- ----------------------- -----------------------
  B14                     AI Agent Architecture   Agent design, planning,
                                                  reasoning, tools,
                                                  orchestration, Lambda,
                                                  API Gateway, Step
                                                  Functions

  B15                     Strands Agents          Strands SDK, agent
                                                  execution, tools, model
                                                  providers, deployment
                                                  on Lambda and
                                                  containers

  B16                     Amazon Bedrock Agents   Agent configuration,
                                                  action groups,
                                                  knowledge bases, Lambda
                                                  integration, session
                                                  management

  B17                     Amazon Bedrock          Runtime, Gateway,
                          AgentCore               Identity, Memory,
                                                  observability,
                                                  deployment and
                                                  enterprise agent
                                                  operations

  B18                     Multi-Agent Systems     Supervisor,
                                                  collaborator, routing,
                                                  delegation,
                                                  coordination,
                                                  communication and
                                                  failure handling

  B19                     Model Context Protocol  MCP architecture,
                          (MCP)                   clients, servers,
                                                  tools, resources,
                                                  prompts, transport,
                                                  authentication and AWS
                                                  integrations

  B20                     Agent Tool Integration  Lambda, API Gateway,
                                                  AppSync, external APIs,
                                                  databases, SQS, SNS,
                                                  EventBridge and tool
                                                  authorization

  B21                     Agent Memory and State  Short-term and
                                                  long-term memory,
                                                  session state,
                                                  DynamoDB, S3,
                                                  ElastiCache and
                                                  persistent context

  B22                     Workflow Orchestration  Step Functions,
                                                  EventBridge, SQS, SNS,
                                                  retries, callbacks,
                                                  error handling,
                                                  asynchronous execution
                                                  and workflow state

  B23                     Human-in-the-Loop AI    Human approval, Amazon
                                                  Augmented AI, Amazon
                                                  Connect, review
                                                  workflows, escalation
                                                  and confidence
                                                  thresholds

  B24                     Enterprise Integration  API Gateway, AppSync,
                                                  Lambda, ECS, EKS,
                                                  Fargate, MSK,
                                                  EventBridge, AppFlow,
                                                  Cognito, databases,
                                                  CI/CD and hybrid
                                                  integration
  -----------------------------------------------------------------------

## Section 3 --- Responsible AI, Safety & Security

**B25--B29 \| 5 batches**

  -----------------------------------------------------------------------
  Batch                   Topic                   Coverage
  ----------------------- ----------------------- -----------------------
  B25                     Bedrock Guardrails      Content filters, denied
                                                  topics, sensitive
                                                  information filters,
                                                  contextual grounding,
                                                  automated reasoning
                                                  checks and guardrail
                                                  APIs

  B26                     Prompt Injection and AI Direct/indirect prompt
                          Threats                 injection, data
                                                  poisoning, model abuse,
                                                  insecure output
                                                  handling, OWASP LLM
                                                  risks and threat
                                                  mitigation

  B27                     Data Security and       IAM, KMS, Secrets
                          Privacy                 Manager, Macie, S3
                                                  encryption, VPC,
                                                  PrivateLink, WAF,
                                                  Cognito and data
                                                  protection

  B28                     AI Governance and       CloudTrail, AWS Config,
                          Compliance              Audit Manager,
                                                  Artifact, Security Hub,
                                                  IAM Access Analyzer,
                                                  compliance evidence and
                                                  governance

  B29                     Responsible AI          Bias, fairness,
                          Implementation          explainability,
                                                  transparency, SageMaker
                                                  Clarify, Model Monitor,
                                                  Model Cards, human
                                                  oversight and
                                                  responsible deployment
  -----------------------------------------------------------------------

## Section 4 --- Optimization

**B30--B33 \| 4 batches**

  -----------------------------------------------------------------------
  Batch                   Topic                   Coverage
  ----------------------- ----------------------- -----------------------
  B30                     GenAI Cost Optimization Bedrock pricing models,
                                                  token costs, caching,
                                                  batching, model
                                                  selection, Cost
                                                  Explorer, Cost Anomaly
                                                  Detection and S3 cost
                                                  optimization

  B31                     Performance             Latency, throughput,
                          Optimization            concurrency, streaming,
                                                  prompt optimization,
                                                  inference optimization,
                                                  Lambda performance and
                                                  caching

  B32                     Scalability and         Auto Scaling, ECS, EKS,
                          Resilience              Lambda concurrency,
                                                  load balancing,
                                                  retries, throttling,
                                                  fault tolerance,
                                                  multi-AZ and disaster
                                                  recovery

  B33                     Production              CloudWatch, CloudWatch
                          Observability           Logs, X-Ray, Managed
                                                  Grafana, tracing,
                                                  metrics, dashboards,
                                                  alerts and GenAI
                                                  observability
  -----------------------------------------------------------------------

## Section 5 --- Testing & Troubleshooting

**B34--B36 \| 3 batches**

  -----------------------------------------------------------------------
  Batch                   Topic                   Coverage
  ----------------------- ----------------------- -----------------------
  B34                     GenAI Evaluation        Model evaluation,
                          Framework               quality metrics,
                                                  accuracy, relevance,
                                                  faithfulness, safety,
                                                  SageMaker evaluation
                                                  capabilities and
                                                  LLM-as-a-Judge

  B35                     RAG and Agent           Retrieval quality,
                          Evaluation              precision, recall,
                                                  groundedness, agent
                                                  task success, tool-use
                                                  accuracy and regression
                                                  evaluation

  B36                     GenAI Testing and       Unit/integration
                          Troubleshooting         testing, load testing,
                                                  Bedrock errors, IAM
                                                  failures, throttling,
                                                  networking, CloudWatch,
                                                  CloudTrail, X-Ray and
                                                  CI/CD troubleshooting
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Supporting AWS Services --- Coverage Checklist

The following categories are included in the official AIP-C01 in-scope
services list. The service list is non-exhaustive; always check the
current official exam guide for updates.

  -----------------------------------------------------------------------
  AWS category            Services to study       Primary batches
  ----------------------- ----------------------- -----------------------
  Analytics               Athena, EMR, Glue,      B05--B10, B24
                          Kinesis, OpenSearch,    
                          QuickSight, Amazon MSK  

  Application Integration AppFlow, AppConfig,     B14, B20, B22, B24
                          EventBridge, SNS, SQS,  
                          Step Functions          

  Compute                 App Runner, EC2,        B01, B14, B24, B32
                          Lambda, Lambda@Edge,    
                          Outposts, Wavelength    

  Containers              ECR, ECS, EKS, Fargate  B01, B15, B17, B24, B32

  Customer Engagement     Amazon Connect          B23, B24

  Database                Aurora, DocumentDB,     B08--B11, B21, B24
                          DynamoDB, DynamoDB      
                          Streams, ElastiCache,   
                          Neptune, RDS            

  Developer Tools         Amplify, CDK, CLI,      B03, B15, B17, B24,
                          CloudFormation,         B33, B36
                          CodeArtifact,           
                          CodeBuild, CodeDeploy,  
                          CodePipeline, Kiro,     
                          SDKs, X-Ray             

  Machine Learning        Bedrock, AgentCore,     B02--B07, B11--B19,
                          Knowledge Bases, Prompt B23, B29, B34
                          Management, Prompt      
                          Flows, SageMaker AI and 
                          relevant capabilities,  
                          Comprehend, Kendra,     
                          Lex, Q Business, Q      
                          Developer, Rekognition, 
                          Textract, Transcribe,   
                          Titan, Augmented AI     

  Management & Governance Auto Scaling,           B01, B28, B30--B36
                          CloudTrail, CloudWatch, 
                          CloudWatch Logs,        
                          CloudWatch Synthetics,  
                          Cost Anomaly Detection, 
                          Cost Explorer, Managed  
                          Grafana, Service        
                          Catalog, Systems        
                          Manager,                
                          Well-Architected Tool   

  Migration & Transfer    DataSync, Transfer      B05, B24, B32
                          Family                  

  Networking & Content    API Gateway, AppSync,   B01, B20, B24, B27, B32
  Delivery                CloudFront, ELB, Global 
                          Accelerator,            
                          PrivateLink, Route 53,  
                          VPC                     

  Security, Identity &    Cognito, Encryption     B25--B29
  Compliance              SDK, IAM, IAM Access    
                          Analyzer, IAM Identity  
                          Center, KMS, Macie,     
                          Secrets Manager, WAF    

  Storage                 EBS, EFS, S3, S3        B05, B09, B11, B21,
                          Intelligent-Tiering, S3 B27, B30, B32
                          Lifecycle, S3           
                          Cross-Region            
                          Replication             
  -----------------------------------------------------------------------

### Supplemental services

Some services appear in third-party study references or are useful in
related architectures but are not necessarily named in the current
official in-scope list. Examples include AWS Config, Amazon Inspector,
AWS Trusted Advisor and AWS Audit Manager. Cover their purpose and
relevant distinctions where useful, but distinguish supplemental
material from the official service checklist.

------------------------------------------------------------------------

## Depth of Study

Use three levels of depth so preparation time is spent according to exam
relevance.

-   **Level 1 --- Deep:** Architecture, implementation, APIs, IAM,
    integration patterns, limitations, troubleshooting and
    scenario-based questions.
-   **Level 2 --- Practical:** Purpose, use cases, architecture,
    integrations, selection criteria and important trade-offs.
-   **Level 3 --- Awareness:** What the service does, when to choose it,
    alternatives and common exam distinctions.

  Service group                                   Suggested depth
  ----------------------------------------------- ------------------------
  Bedrock, Knowledge Bases, Agents, AgentCore     Deep
  Lambda, ECS, EKS, API Gateway, Step Functions   Deep
  IAM, KMS, S3, DynamoDB, OpenSearch              Deep
  EventBridge, SQS, SNS, CloudWatch               Deep
  SageMaker AI, CloudTrail, VPC, CodePipeline     Practical to Deep
  DataSync, Outposts, Wavelength, App Runner      Awareness to Practical

## Official Exam Domain Weighting

Use the official exam guide's domain weights to prioritize study and
mock-question distribution.

  Official domain                                                Weight
  ------------------------------------------------------------ --------
  Foundation Model Integration, Data Management & Compliance        31%
  Implementation & Integration                                      26%
  AI Safety, Security & Governance                                  20%
  Operational Efficiency & Optimization                             12%
  Testing, Validation & Troubleshooting                             11%

**Note:** These are the official exam domains. The 36 batches are our
custom learning plan mapped to the exam objectives; they are not
official AWS exam domains.

------------------------------------------------------------------------

## Study and Quiz Rules

1.  The syllabus contains exactly **36 batches (B01--B36)**. Do not add
    or remove batches.
2.  Preserve the batch names and sequence.
3.  Cover both GenAI-specific services and conventional AWS services.
4.  Teach through enterprise architecture scenarios and practical
    implementation examples.
5.  For relevant services, explain selection criteria, alternatives,
    IAM, networking, cost, performance, scalability, resilience and
    troubleshooting.
6.  Verify changing AWS features, APIs, quotas, pricing and regional
    availability against current official AWS documentation.
7.  Distinguish generally available capabilities from preview
    capabilities.
8.  Use the official AWS exam guide and in-scope services list as the
    source of truth. Clearly label supplemental material from
    third-party references.
9.  Quiz one question at a time. Wait for the learner's answer before
    presenting the next question.
10. After each answer, evaluate correctness, explain every option,
    discuss architecture trade-offs and exam traps, then ask the next
    question.
11. Track performance and use it to identify weak areas and guide
    revision.

## Primary References

-   [AWS Certified Generative AI Developer -- Professional (AIP-C01)
    exam
    guide](https://docs.aws.amazon.com/aws-certification/latest/ai-professional-01/ai-professional-01.html)
-   [Official AIP-C01 in-scope AWS
    services](https://docs.aws.amazon.com/aws-certification/latest/ai-professional-01/aip-01-in-scope-services.html)

------------------------------------------------------------------------

**Final syllabus: 36 batches, five study sections, with GenAI and
supporting AWS services integrated throughout.**
