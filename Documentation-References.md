# Documentation & References

This page lists all **technical, architectural, and external references** used in the REMEZ platform.
It is intended for developers, reviewers, and researchers who require a precise implementation context.

### 1. System Architecture

#### Backend
- **Framework**: Django + Django REST Framework
- **Authentication**:
  - JWT (SimpleJWT)
  - Google OAuth (custom integration)
- **Email System**:
  - SMTP-based email delivery
- **Database**:
  - PostgreSQL
- **API Documentation**:
  - DRF Spectacular (OpenAPI 3.0)

#### Frontend
- **Framework**: React
- **Routing**: React Router
- **State Handling**: Local component state
- **Visualization**:
  - Chart.js
- **Build Tools**:
  - Vite / React build

#### Pipeline Service
- **Protocol**: REST
- **Integration**:
  - External pipeline service
  - Result identification via `external_id`.
- **Timeout Handling**:
  - Configurable timeout threshold


### 2. Backend Documentation References

#### Django & DRF
- Django Documentation  
  https://docs.djangoproject.com/
- Django REST Framework  
  https://www.django-rest-framework.org/

#### Authentication & Security
- Django Allauth  
  https://django-allauth.readthedocs.io/
- Simple JWT  
  https://django-rest-framework-simplejwt.readthedocs.io/

#### API Schema
- DRF Spectacular  
  https://drf-spectacular.readthedocs.io/



### 3. Frontend Documentation References

#### React Ecosystem
- React  
  https://react.dev/
- React Router  
  https://reactrouter.com/

#### Charts & Visualization
- Chart.js  
  https://www.chartjs.org/


### 4. Pipeline & Networking

#### HTTP & Requests
- Python Requests  
  https://docs.python-requests.org/

#### REST Conventions
- REST API Design  
  https://restfulapi.net/


### 5. Database & ORM

- PostgreSQL  
  https://www.postgresql.org/docs/
- Django ORM  
  https://docs.djangoproject.com/en/stable/topics/db/


### 6. Email & Notifications

#### SMTP
- SMTP Protocol  
  https://datatracker.ietf.org/doc/html/rfc5321

#### Django Email
- Django Email Backend  
  https://docs.djangoproject.com/en/stable/topics/email/


### 7. Error Handling & Status Codes

- HTTP Status Codes  
  https://developer.mozilla.org/en-US/docs/Web/HTTP/Status


### 8. Deployment & Environment

#### Environment Configuration
- Django Settings  
  https://docs.djangoproject.com/en/stable/topics/settings/

#### Logging
- Python Logging  
  https://docs.python.org/3/library/logging.html


### 9. OpenAPI & API Usage

- OpenAPI Specification  
  https://spec.openapis.org/oas/latest.html
- Swagger UI  
  https://swagger.io/tools/swagger-ui/


### 10. When to Use This Page

Use this page when you need:

- Authoritative technical references
- Implementation validation
- External documentation sources

For endpoint-level details, continue to **API Endpoints**.


