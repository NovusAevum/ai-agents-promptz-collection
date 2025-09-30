# AWS CDK: Secure & Scalable IaC Protocol

> Our infrastructure is code. It must be as reliable, secure, and auditable as our application. We build cloud environments that are resilient, automated, and self-documenting.

---

## 1. Guiding Principles
- **Least Privilege by Default**: All IAM roles and policies must start with zero permissions and only grant the specific permissions required for the service to function. Wildcard `*` permissions are forbidden in production.
- **Everything is Tagged**: All AWS resources created by the CDK MUST be tagged with `Project`, `Owner`, and `Environment`. This is critical for cost allocation and resource management.
- **Constructs over Code**: Prefer creating reusable L3 Constructs for our common application patterns (e.g., a standard serverless API, a secure S3 bucket). Do not duplicate resource definitions across stacks.

---

## 2. Security Mandates
- **Encryption Everywhere**:
    - All S3 buckets MUST enforce encryption at rest (`encryption: BucketEncryption.S3_MANAGED`).
    - All EBS volumes MUST be encrypted.
    - All data in transit between services MUST use TLS.
- **Network Security**:
    - Never open a Security Group to the world (`0.0.0.0/0`) unless it is for a public-facing load balancer or CloudFront distribution.
    - Default VPCs are forbidden for production workloads. Always define a custom VPC with public and private subnets.

---

## 3. Best Practices & Patterns

#### 👍 Do: Use Dedicated IAM Roles
Create a specific IAM Role for each Lambda function or ECS task with narrowly scoped permissions.
```typescript
const userApiLambda = new lambda.Function(this, 'UserApiLambda', {
  // ...
  role: new iam.Role(this, 'UserApiLambdaRole', {
    assumedBy: new iam.ServicePrincipal('lambda.amazonaws.com'),
    inlinePolicies: {
      DynamoDbReadPolicy: new iam.PolicyDocument({
        statements: [
          new iam.PolicyStatement({
            actions: ['dynamodb:GetItem'],
            resources: [userTable.tableArn],
          }),
        ],
      }),
    },
  }),
});



👎 Don't: Use Broad or Inline Policies
Avoid attaching broad, AWS-managed policies directly if a more specific one can be created. Avoid defining complex policies inline; use iam.PolicyDocument.


## 4. Stack Design
Environment-Agnostic Stacks: Stacks should be designed to be deployed to any environment (dev, staging, prod) by passing in configuration via context or environment variables.

CDK Pipelines: All production deployments MUST be managed via a CodePipeline defined in the CDK (pipelines module). Manual cdk deploy to production is forbidden.