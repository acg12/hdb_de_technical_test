# Architectural Designs Assumptions

## Data Ingestion diagram
1. Assume that data.gov.sg supports file downloads via HTTPS and file sizes
2. Ingestion runs as a scheduled batch job, for example daily, triggered by Amazon EventBridge Scheduler which triggers Lambda Function to pull and stream data straight into S3 multi-part upload.
3. Ingestion worker runs in private subnets with no public IP and no direct Internet Gateway route.
4. Outbound HTTPS calls to data.gov.sg traverse a NAT Gateway in a public subnet
5. Traffic from the VPC to S3 uses S3 Gateway VPC Endpoint, so traffic is still private as it uses the AWS network path instead of public netwrok.
6. Large files greater than 100 MB re handled using streaming ingestion and S3 multi-part upload.
7. S3 bucket uses encryption and lifecycle policies.
8. On success of the Lambda function pulling all new files, a Glue ETL Job will be triggered to do cleaning/validation/transformation as detailed in the notebook.
9. Glue crawlers feed data schema into AWS Glue Data Catalog to be used by AWS Athena later on.
10. AWS Lambda assumes IAM role with least-privileges to perform operations to S3.

## Data Exploitation diagram
1. Tableau is run on AWS, hence all underlying Tableau servers are managed on AWS, on EC2 instances inside private subnets and accessed through a controlled entry path through Application Load Balancer (ALB)
2. Tableau servers reach Athena API through Athena Interfae VPC Endpoint with AWS PrivateLink.
3. AWS Glue Data Catalog stores table schema and partition metadata required by Athena.
4. Athena reads curated data and writes query results to Amazon S3 through the Amazon network, not public network.