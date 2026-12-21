# Maruti Suzuki Developer Portal

## 1. Project Overview

The Maruti Suzuki Developer Portal is a platform designed to expose Maruti Suzuki services and APIs to external organizations, partners, clients, and developers.

The portal enables developers and organizations to discover APIs, create applications, subscribe to services, access API documentation, and test integrations before consuming services in their own applications or products.

It also provides administrative functionality for managing users, registration requests, category subscription requests, and notifications. The Production environment provides additional functionality for monitoring application activity, API consumption, and associated costs.

### Key Objectives
- Centralized API and service catalogue.
- User registration and approval.
- Application creation and service subscription.
- API documentation through Swagger.
- Integration examples through Code Sandbox.
- API testing through Try Out.
- Administrative request and user management.
- Production API usage and cost monitoring.

## 2. Portal Environments

The portal consists of two environments:

1. Pre-Production Environment
2. Production Environment

**Pre-Production:** Used for onboarding, application creation, service discovery, subscription, and API testing.

**Production:** Used for approved production access, application and service management, administration, and usage and cost monitoring.

## 3. Pre-Production Environment

### 3.1 Public Portal Modules

| Module | Description |
|---|---|
| Home | Portal landing page |
| Product | API categories and services |
| What's New | Latest portal and service updates |
| Contact Us | Contact information |
| FAQ | Frequently asked questions |
| Sign In | User authentication |

### 3.2 User Registration and Approval

Users must register before signing in. Registration includes user category, organization selection, and other required details.

The submitted registration request is forwarded to the Admin. The Admin can approve or reject the request. Once approved, the user receives an email notification and can sign in.

![User Registration and Approval](01-registration-approval.png)

## 4. Product Module – API Catalogue

The Product module provides a catalogue of available API categories and services.

### 4.1 API Categories
The identified categories include:
- Customer
- General
- OCR
- Operation
- Parking Management
- Partner

### 4.2 Services
Examples of available services include:
- Campaign Notification
- Dealer Locator
- Dealer Management Service
- Dealer Management System

### 4.3 APIs

Each service contains individual APIs.

Example: Dealer Locator

| API | HTTP Method |
|---|---|
| Dealer Master API | GET |
| Nearest Dealer API | GET |
| Appointment Booking API | POST |
| AM List Desk API | POST |

Users can open individual APIs to view their details and integration requirements.

## 5. API Details and Documentation

The API details page provides information required to understand and integrate an API.

### 5.1 API Information
- API purpose and description.
- Required parameters.
- Request body parameters.
- API request information.
- Integration instructions.
- Swagger-based API documentation.

### 5.2 Swagger Documentation

Swagger provides API specifications and documentation, helping developers understand endpoints, HTTP methods, parameters, and request structures. Swagger documentation is also available separately from the portal.

### 5.3 Code Sandbox

Code Sandbox provides example integration code to help developers understand how to consume APIs from their own applications or products.

### 5.4 Try Out

Try Out allows users to test APIs directly through the portal. Users must subscribe to the relevant service before using this functionality.

Depending on the API authentication flow, users may need to provide:
- X-API-Key
- Authentication token
- Required parameters
- Request body

Token generation differs across API categories and services. Some flows use an X-API-Key, while others may require information such as a mobile number.

## 6. Application Module

The Application module allows users to create and view their applications. An application must be created before subscribing to a service.

### 6.1 Application Creation

1. Navigate to the Product module.
2. Select the required API category.
3. Choose the application creation option.
4. Enter the application name.
5. Select a plan.
6. Create the application.

The created application becomes available in the Application module.

![Application Creation Workflow](02-application-creation.png)

### 6.2 Application Listing

The Application module displays the applications created by the user and their relevant information.

## 7. Service Subscription

Users subscribe to services for their created applications.

### Subscription Process

1. Open Product.
2. Select the required category.
3. Select a service.
4. Click Subscribe.
5. Select the application.
6. Select the applicable plan.
7. Submit the subscription.

After subscription, relevant application and service subscription details become available, including required API credentials where applicable.

![Service Subscription Workflow](03-service-subscription.png)

## 8. API Integration and Testing Workflow

The complete integration journey includes:
1. User registration and approval.
2. Application creation.
3. Service subscription.
4. API documentation review.
5. Code Sandbox integration examples.
6. Access to Try Out.
7. Providing required credentials and parameters.
8. Executing the API request.
9. Viewing the API response.

![API Integration and Try Out Workflow](04-api-try-out.png)

## 9. Pre-Production to Production Access

To access Production, users submit an NFR form from Pre-Production.

### 9.1 NFR Form

The form includes information such as:
- Login details.
- Required categories.
- Services or subscriptions being requested.
- Applicable plan.
- Purpose and relevant details.

### 9.2 Admin Approval

The request is forwarded to the Production Admin. The Admin reviews and validates the submitted information. If approved, the user receives a notification and can access Production.

![Pre-Production to Production Access](05-nfr-production-access.png)

## 10. Production Environment

The Production environment includes the following modules:

| Module | Description |
|---|---|
| Admin | Administrative management |
| Product | API categories, services, and APIs |
| Application | Application-related information |
| Dashboard | Application usage, API consumption, and cost visibility |

Dashboard is an additional module available in Production.

## 11. Admin Module

The Admin module provides administrative functionality. The identified sections include:
- User Management
- Request Management
- Request Category Management
- Notification Management

### 11.1 User Management

Allows administrators to manage registered users, review user information, and perform user management operations, including deleting users where required.

### 11.2 Request Management

Allows administrators to review and process incoming requests.

**User Registration Requests**
- View registration requests.
- Review user information.
- Approve requests.
- Reject requests.
- Delete requests where required.

**Category Subscription Requests**
- Review category subscription requests.
- Approve or allow requests.
- Reject requests.
- Delete requests.

**Request Filters**

Identified filters include:
- Status: Approved, Deleted, Pending.
- Email address.
- Category for category subscription requests.

### 11.3 Request Category Management

Provides an administrative section related to category request management. Exact operations require further confirmation.

### 11.4 Notification Management

Provides administrative functionality for managing portal notifications. Exact operations require further confirmation.

## 12. Production Dashboard

The Production Dashboard provides visibility into application activity, API consumption, data usage, and associated costs.

It has two primary perspectives:
1. Admin Dashboard.
2. User Dashboard.

### 12.1 Admin Dashboard

The Admin can view information across users and their applications.

The dashboard provides visibility into:
- User details.
- Applications associated with users.
- Subscribed categories and services.
- Relevant application and subscription information.
- API usage and cost information.

The Admin can also manage API costs for different APIs.

### 12.2 User Dashboard

Users can view information related to their own applications and subscriptions.

The dashboard provides:
- Created applications.
- Subscribed categories and services.
- Data consumed.
- Number of APIs consumed.
- Associated API costs.

Users can view costs for particular APIs and across the categories they use.

### 12.3 Usage and Cost Charts

The dashboard uses graphical representations, including:
- Line charts.
- Pie charts.

These charts provide visual information about API consumption and cost distribution.

### 12.4 Admin and User Dashboard Comparison

| Capability | Admin | User |
|---|---|---|
| Application information | Across users | Own applications |
| Subscribed services | Across users | Own subscriptions |
| Category information | Across users | Own subscriptions |
| API consumption | Administrative overview | Own usage |
| Data consumption | Administrative overview | Own usage |
| API costs | Across users and APIs | Own API usage |
| Manage API costs | Yes | No |

![Production Dashboard – Admin and User Views](06-production-dashboard.png)

## 13. Overall Functional Architecture

The portal's functional structure includes Pre-Production and Production. The NFR approval process connects the two environments.

**Pre-Production**
- Public Portal
- Registration and Approval
- Product and API Catalogue
- API Documentation
- Code Sandbox
- Application Management
- Service Subscription
- Try Out
- NFR Submission

**Production**
- Admin
- Product
- Application
- Dashboard
- User Management
- Request Management
- Request Category Management
- Notification Management
- API Usage and Cost Monitoring

![Overall Functional Architecture](07-overall-functional-architecture.png)

## 14. Key Business Workflows

### Workflow 1: User Onboarding
Registration → Admin Review → Approval or Rejection → Email Notification → Sign In.

### Workflow 2: Application Creation
Product → Select Category → Create Application → Enter Name → Select Plan → Application Created.

### Workflow 3: Service Subscription
Product → Select Category → Select Service → Subscribe → Select Application → Select Plan → Subscription Details.

### Workflow 4: API Integration and Testing
API Details → Swagger Documentation → Code Sandbox → Service Subscription → Try Out → API Execution → Response.

### Workflow 5: Production Access
Pre-Production → NFR Form → Production Admin Review → Approval → Notification → Production Login.

### Workflow 6: Production Monitoring
Production Dashboard → Application and Subscription Information → API Consumption → Data Usage → Cost Information.

## 15. Architecture and Implementation Scope

This document describes the functional architecture and business workflows based on the identified portal features.

The following implementation-level details have not been assumed:
- Frontend and backend technology architecture.
- Database design.
- API gateway and backend service topology.
- Internal authentication implementation.
- Detailed token-generation implementation.
- Deployment infrastructure.
- API usage metering implementation.
- Automatic cost calculation logic.

These details should be added only after verification against the actual implementation or approved technical documentation.

## 16. Project Summary

The Maruti Suzuki Developer Portal provides a centralized platform for discovering, subscribing to, integrating, and testing Maruti Suzuki APIs and services.

It supports the developer journey from registration and approval through application creation, service subscription, API documentation, integration, and testing.

The Pre-Production environment allows developers to explore and validate integrations before requesting Production access through the NFR approval process.

The Production environment provides administrative capabilities, application and subscription visibility, API usage monitoring, and cost-related insights through dashboards.

The portal therefore supports API discovery, partner integration, controlled access, and production usage monitoring.
