
---

# Three-tier Web App (Terraform on GCP)

This repository contains Terraform code deployed by the **Jump Start Solution (JSS)** titled *Three-tier web application*.
The source code for the web application (frontend and middleware) can be found at: [github.com/GoogleCloudPlatform/deploystack-three-tier-app](https://github.com/GoogleCloudPlatform/deploystack-three-tier-app).

---

## Tagline

**Create a web app using a three-tiered architecture**

---

## Overview

This solution quickly and securely creates a web application with a three-tiered architecture:

* **Front End**: Handles user requests via two Cloud Run services for high scalability.
* **Middleware/API Layer**: Golang-based API deployed on Cloud Run for easy scaling and multi-language support.
* **Backend**: Cloud SQL (PostgreSQL by default) for database storage, with caching via Memorystore for Redis to serve frequent requests efficiently.

For DevOps, **Cloud Build** is used to package and deploy containers to Cloud Run services.

---

## Architecture

**Flow of a user request:**

1. User sends a request to the **Front End** (Cloud Run).
2. Request goes to the **Middleware/API Layer** (Cloud Run).
3. Frequent requests are served from **Memorystore for Redis**.
4. New requests are served from **Cloud SQL**.
5. Response is returned to the user.

![Architecture Diagram](path/to/diagram.png)

---

## Usage

### Basic Module Example

```hcl
module "three_tier_app" {
  source  = "terraform-google-modules/three-tier-app/google"
  version = "~> 0.1"

  project_id = var.project_id
  region     = "us-central1"
  zone       = "us-central1-a"
}
```

Functional examples are included in the `examples` directory.

---

## Inputs

| Name            | Description                                     | Type         | Default                                                   | Required |
| --------------- | ----------------------------------------------- | ------------ | --------------------------------------------------------- | -------- |
| database_type   | Cloud SQL database flavor (mysql or postgresql) | string       | "postgresql"                                              | no       |
| deployment_name | Prefix for resource names                       | string       | "three-tier-app"                                          | no       |
| enable_apis     | Enable underlying APIs                          | string       | true                                                      | no       |
| labels          | Map of labels for resources                     | map(string)  | `{"three-tier-app": true}`                                | no       |
| project_id      | GCP Project ID                                  | string       | n/a                                                       | yes      |
| region          | Compute region                                  | string       | "us-central1"                                             | no       |
| run_roles_list  | Roles required for Cloud Run                    | list(string) | `["roles/cloudsql.instanceUser","roles/cloudsql.client"]` | no       |
| zone            | Compute zone                                    | string       | "us-central1-a"                                           | no       |

---

## Outputs

| Name          | Description                           |
| ------------- | ------------------------------------- |
| endpoint      | URL of the front end                  |
| neos_toc_url  | URL to launch the in-console tutorial |
| sqlservername | Randomly generated database name      |

---

## Requirements

### Software

* Terraform v0.13
* Terraform GCP Provider v3.0

### Service Account

A service account with the following roles is required:

* `roles/storage.admin`

Use Project Factory and IAM modules to provision the service account with required roles.

### APIs

Enable the following APIs in your GCP project:

* Google Cloud Storage JSON API: `storage-api.googleapis.com`

Project Factory can help provision a project with required APIs.

---

## Contributing

Refer to the [contribution guidelines](link-to-contrib-guidelines) for information on contributing.

---

## Security

See [security disclosure process](link-to-security-disclosure) for reporting vulnerabilities.

---


هل تحب أعمل لك ده دلوقتي؟
