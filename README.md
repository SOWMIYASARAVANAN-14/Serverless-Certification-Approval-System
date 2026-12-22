# Serverless Certification Approval System

A serverless certification approval workflow built using **AWS Lambda, Amazon API Gateway, AWS Step Functions, Amazon DynamoDB, IAM, and Amazon CloudWatch**.

This project automates certification requests and implements a manager approval process using Step Functions callback task tokens.

## Architecture Diagram

```mermaid
flowchart TB
    User([User / Client])

    subgraph AWS["AWS Cloud"]
        API["Amazon API Gateway"]

        subgraph SF["AWS Step Functions - Standard Workflow"]
            Submit["SubmitRequestFunction"]
            Notify["NotifyManagerFunction"]
            Wait["Wait for Manager Approval"]
            Handle["HandleApprovalFunction"]
            Check["CheckStatusFunction"]
        end

        DB[("Amazon DynamoDB<br/>CertificationRequests")]
        CW["Amazon CloudWatch Logs"]
    end

    Manager["Manager / Approver"]

    User -->|"POST /request"| API
    API --> Submit
    Submit -->|"Save request"| DB
    Submit -->|"Start execution"| SF

    SF --> Notify
    Notify -->|"Log approval task token"| CW
    Notify -->|"Send approval request"| Manager
    Manager -->|"Approval decision + task token"| API

    API -->|"POST /approval"| Handle
    Handle -->|"SendTaskSuccess"| Wait
    Wait -->|"Resume workflow"| SF

    SF -->|"Update request status"| DB

    User -->|"GET /request/{requestId}"| API
    API --> Check
    Check -->|"Read request status"| DB
    Check -->|"Return status"| User

    classDef api fill:#7B3FB5,color:#fff,stroke:#54258A;
    classDef lambda fill:#F28C28,color:#fff,stroke:#C56A12;
    classDef database fill:#3566C8,color:#fff,stroke:#20458C;
    classDef workflow fill:#C93678,color:#fff,stroke:#922252;
    classDef external fill:#E5E5E5,color:#222,stroke:#888;

    class API api;
    class Submit,Notify,Handle,Check lambda;
    class DB database;
    class SF,Wait workflow;
    class User,Manager external;
```

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon API Gateway | Exposes HTTP API endpoints |
| AWS Lambda | Executes Python backend functions |
| AWS Step Functions | Orchestrates the approval workflow |
| Amazon DynamoDB | Stores certification request details and status |
| AWS IAM | Manages permissions between AWS services |
| Amazon CloudWatch | Stores Lambda logs and debugging information |

## Lambda Functions

| Function | Responsibility |
|---|---|
| SubmitRequestFunction | Accepts certification requests and starts the workflow |
| NotifyManagerFunction | Handles the manager notification and approval task token |
| HandleApprovalFunction | Processes the manager's approval decision |
| CheckStatusFunction | Retrieves the certification request status |

## Workflow

1. User submits a certification request through API Gateway.
2. SubmitRequestFunction processes the request.
3. Request information is stored in DynamoDB.
4. Step Functions starts the approval workflow.
5. NotifyManagerFunction handles the manager approval notification.
6. The workflow waits for approval using a callback task token.
7. The manager submits an APPROVED or REJECTED decision.
8. HandleApprovalFunction processes the decision and resumes the workflow.
9. The final request status can be retrieved through the status API.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/request` | Submit a certification request |
| POST | `/approval` | Submit an approval decision |
| GET | `/request/{requestId}` | Check request status |

## Sample API Request

**Submit Certification Request**

```json
{
  "name": "Alice",
  "course": "AWS Certified Developer",
  "cost": 150
}
```

**Sample Response**

```json
{
  "requestId": "your-request-id",
  "executionArn": "your-execution-arn"
}
```

**Approval Request**

```json
{
  "requestId": "your-request-id",
  "decision": "APPROVED",
  "taskToken": "your-task-token"
}
```

## Project Structure

```text
serverless-certification-approval-system/
│
├── src/
│   ├── submit_request.py
│   ├── notify_manager.py
│   ├── handle_approval.py
│   └── check_status.py
│
├── step-functions-definition.json
├── EXPLANATION.md
└── README.md
```

## Deployment

The project resources can be deployed manually through the AWS Management Console.

1. Create the DynamoDB table.
2. Create the IAM execution role for Lambda.
3. Deploy the four Lambda functions.
4. Create the Step Functions Standard Workflow.
5. Configure the Lambda environment variables.
6. Create the HTTP API using API Gateway.
7. Configure API routes and Lambda integrations.
8. Test request submission, manager approval and status retrieval.

Refer to the project source files and workflow definition for implementation details.

## Key Concepts Demonstrated

- Serverless Architecture
- Event-Driven Workflow Orchestration
- AWS Lambda Integration
- REST API Development
- DynamoDB Data Persistence
- Step Functions Callback Pattern
- IAM Permissions and Roles
- CloudWatch Logging
- Asynchronous Approval Processing

## Project Status

**Successfully implemented and tested.**

The AWS resources may be stopped or deleted after testing to avoid ongoing infrastructure costs. The GitHub repository preserves the source code, architecture and deployment documentation.

## Author

**Sowmiya S**

