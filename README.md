# MonitorIt: Monitoring My Web App on Azure

I monitor a Node.js web app hosted on Azure App Service using Azure Monitor and Log Analytics.

## What I Built

- A Node.js web app hosted on Azure App Service.
- A Log Analytics workspace for application HTTP logs.
- KQL queries for requests, errors, and slowest pages.
- An email alert for more than 5 server errors in 5 minutes.
- An Azure dashboard showing application metrics.

## The Four Golden Signals

| Signal | How I Measure It |
|---|---|
| Latency | Response Time and p95 request duration |
| Traffic | Requests over time |
| Errors | HTTP responses with status 400 or higher |
| Saturation | CPU Time |

## Project Structure

- `app/` - Node.js application
- `infra/` - Azure setup and alert scripts
- `queries/` - KQL monitoring queries
- `dashboards/` - Exported Azure dashboard
- `docs/` - Dashboard screenshot

## What I Learned

1. Deploying a web application with Azure App Service.
2. Querying application logs with KQL.
3. Creating Azure Monitor alerts.
4. Building an Azure monitoring dashboard.

## Dashboard Screenshot

![MonitorIt Azure Dashboard](docs/dashboard.png)
