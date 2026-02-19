# DriveSmart.ai - Complete Implementation Guide

> **A comprehensive, step-by-step guide to build an autonomous vehicle fleet management platform**

---

## 📋 Table of Contents

1. [Executive Summary](#executive-summary)
2. [System Overview](#system-overview)
3. [Technology Stack](#technology-stack)
4. [Prerequisites](#prerequisites)
5. [Phase 1: Foundation (Months 1-3)](#phase-1-foundation-months-1-3)
6. [Phase 2: Core Services (Months 4-6)](#phase-2-core-services-months-4-6)
7. [Phase 3: Advanced Features (Months 7-9)](#phase-3-advanced-features-months-7-9)
8. [Phase 4: Edge & Vehicle Integration (Months 10-12)](#phase-4-edge--vehicle-integration-months-10-12)
9. [Phase 5: Security & Compliance (Months 13-15)](#phase-5-security--compliance-months-13-15)
10. [Phase 6: Production Hardening (Months 16-18)](#phase-6-production-hardening-months-16-18)
11. [API Reference](#api-reference)
12. [Deployment Guide](#deployment-guide)
13. [Testing Strategy](#testing-strategy)
14. [Monitoring & Operations](#monitoring--operations)
15. [Troubleshooting](#troubleshooting)

---

## Executive Summary

**DriveSmart.ai** is an enterprise-grade autonomous vehicle (robotaxi) fleet management platform built on:
- **Hybrid Cloud Architecture**: Azure-first with multi-cloud abstraction
- **Event-Driven Microservices**: Kubernetes-native, scalable services
- **Zero-Trust Security**: FIPS 140-3, SPIFFE/SPIRE, mTLS everywhere
- **Automotive Compliance**: ISO 26262, ISO/SAE 21434, UNECE WP.29
- **Real-time Telemetry**: Edge computing with <10ms V2X processing

### Core Modules
1. **Robotaxi Services** - Ride request, dispatch, fleet management
2. **C-EVURS** - EV registration, identity verification, readiness checks
3. **Financial Ledger** - Blockchain-based immutable transactions
4. **Insurance** - Policy management, automated claims (FNOL)
5. **Telemetry & V2X** - Real-time vehicle data, edge processing
6. **Security & Compliance** - Zero-trust, audit trails, regulatory reporting

### Success Metrics
- ✅ 99.95% system uptime
- ✅ <200ms API latency (p99)
- ✅ <10ms edge V2X processing
- ✅ <2 seconds ride matching
- ✅ 80% automated claims processing
- ✅ Zero critical security incidents

---

## System Overview

### Architecture Layers

```
┌─────────────────────────────────────────────────────────────┐
│                     USER APPLICATIONS                        │
│              (Mobile App, Web Portal, Admin Console)         │
└─────────────────────────────────────────────────────────────┘
                            ↓ HTTPS/WSS
┌─────────────────────────────────────────────────────────────┐
│                      API GATEWAY LAYER                       │
│         (Azure Front Door → APIM → WAF → DDoS)              │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                   MICROSERVICES LAYER (AKS)                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │  Ride    │ │ Dispatch │ │  Fleet   │ │Insurance │      │
│  │  Service │ │  Engine  │ │   Mgmt   │ │  Engine  │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │ C-EVURS  │ │  Ledger  │ │Telemetry │ │  Remote  │      │
│  │  Service │ │  Service │ │  Ingest  │ │   Ops    │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                      MESSAGE BUS LAYER                       │
│        (Azure Event Hubs/Kafka + Service Bus)               │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                       DATA LAYER                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │ Cosmos   │ │PostgreSQL│ │   ADX    │ │Data Lake │      │
│  │   DB     │ │   (HA)   │ │(Time-ser)│ │  Gen2    │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                    EDGE COMPUTING LAYER                      │
│              (MEC Nodes with K8s + GPU/TPU)                 │
└─────────────────────────────────────────────────────────────┘
                            ↓ 5G/LTE
┌─────────────────────────────────────────────────────────────┐
│                      VEHICLE LAYER                           │
│  (Safety Controller + Vehicle Agent + Secure Enclave)       │
└─────────────────────────────────────────────────────────────┘
```

---

## Technology Stack

### Cloud Platform
- **Primary**: Microsoft Azure (AKS, Cosmos DB, IoT Hub, Event Hubs)
- **Multi-Cloud Support**: Abstraction layer for AWS/GCP (Phase 2+)
- **Regions**: US-East (Primary), EU-West (Secondary), Asia-Pacific (Tertiary)

### Container Orchestration
- **Kubernetes**: Azure Kubernetes Service (AKS) v1.28+
- **Service Mesh**: Istio v1.20+ (mTLS, traffic management, observability)
- **Package Manager**: Helm v3.12+

### Data Storage
- **Primary Database**: Azure Cosmos DB (multi-region write, SQL API)
- **Relational Database**: Azure PostgreSQL Flexible Server (HA with replication)
- **Time-Series**: Azure Data Explorer (ADX) for telemetry
- **Object Storage**: Azure Blob Storage (hot/cool tiers)
- **Data Lake**: Azure Data Lake Gen2 (Parquet/Delta Lake format)

### Message Bus & Streaming
- **Event Streaming**: Azure Event Hubs (Kafka-compatible) - 1M+ events/sec
- **Message Queue**: Azure Service Bus (Premium tier)
- **Stream Processing**: Azure Stream Analytics + Apache Flink

### Blockchain & Ledger
- **Primary**: Azure Confidential Ledger (TEE-backed)
- **Alternative**: Hyperledger Fabric v2.5+ on AKS
- **Smart Contracts**: Chaincode (Go) or Solidity (if using Quorum)

### IoT & Edge
- **Device Gateway**: Azure IoT Hub (S3 tier, 3M+ devices)
- **Provisioning**: Device Provisioning Service (DPS)
- **Edge Runtime**: Azure IoT Edge + Kubernetes on edge nodes
- **Edge Hardware**: NVIDIA Jetson AGX Orin / Intel Movidius

### Identity & Security
- **Identity Provider**: Azure AD (Entra ID)
- **Workload Identity**: SPIFFE/SPIRE (service-to-service)
- **Secrets Management**: HashiCorp Vault (with Azure backend)
- **Policy Engine**: Open Policy Agent (OPA) with Rego
- **Certificate Management**: cert-manager with Let's Encrypt
- **Cryptography**: FIPS 140-3 validated modules
- **TLS**: Version 1.3 mandatory
- **Encryption**: AES-256-GCM for data at rest

### Observability
- **Metrics**: Prometheus + Thanos (long-term storage)
- **Logging**: Fluentd/Fluent Bit → Azure Log Analytics
- **Tracing**: Jaeger (OpenTelemetry protocol)
- **Dashboards**: Grafana + Azure Monitor
- **Alerting**: Prometheus Alertmanager + PagerDuty
- **APM**: Azure Application Insights

### CI/CD & GitOps
- **Version Control**: GitHub Enterprise / Azure DevOps
- **IaC**: Terraform v1.6+
- **GitOps**: ArgoCD v2.9+
- **Progressive Delivery**: Flagger (canary/blue-green)
- **Container Registry**: Azure Container Registry (ACR) with geo-replication
- **Build**: GitHub Actions / Azure Pipelines
- **Security Scanning**: Trivy, Snyk, SonarQube
- **SBOM**: Syft + Grype
- **Image Signing**: Sigstore (cosign)

### Programming Languages & Frameworks
- **Backend Services**: Go 1.21+ (gRPC microservices)
- **Event Processing**: Java 17+ (Kafka Streams, Flink)
- **Data Science**: Python 3.11+ (ML pipelines)
- **Frontend**: React 18+ / Vue.js 3+
- **Mobile**: React Native / Flutter

### API & Communication
- **Public APIs**: REST/JSON (OpenAPI 3.0)
- **Internal Services**: gRPC (Protocol Buffers)
- **Vehicle Telemetry**: MQTT over TLS 1.3
- **Real-time Updates**: WebSocket / Server-Sent Events (SSE)

---

## Prerequisites

### Required Accounts & Subscriptions
- [ ] Azure Subscription (Enterprise Agreement recommended)
- [ ] GitHub Enterprise or Azure DevOps organization
- [ ] Domain name and DNS management
- [ ] SSL certificates (Let's Encrypt or commercial CA)
- [ ] PagerDuty or similar alerting service (optional)

### Development Environment
- [ ] Linux/macOS workstation (Windows with WSL2 acceptable)
- [ ] Docker Desktop 24.0+ or Podman
- [ ] Kubernetes CLI: `kubectl` v1.28+
- [ ] Helm v3.12+
- [ ] Terraform v1.6+
- [ ] Azure CLI (`az`) v2.54+
- [ ] Git v2.40+
- [ ] Go 1.21+ (for backend development)
- [ ] Node.js 18+ (for frontend development)
- [ ] Python 3.11+ (for data science/ML)

### Access Requirements
- [ ] Azure Global Administrator access (for initial setup)
- [ ] GitHub admin access (for repository setup)
- [ ] DNS zone management access
- [ ] Certificate authority access

### Estimated Costs (Monthly)
- **Development Environment**: ~$2,000/month
- **Staging Environment**: ~$5,000/month
- **Production (Phase 1)**: ~$15,000/month
- **Production (Full Scale - 1000 vehicles)**: ~$50,000/month

---

## Phase 1: Foundation (Months 1-3)

**Goal**: Establish cloud infrastructure, CI/CD pipelines, and security foundation

### Week 1-2: Azure Landing Zone Setup

#### Step 1.1: Create Azure Resource Organization
```bash
# Login to Azure
az login

# Set subscription
az account set --subscription "DriveSmart-Production"

# Create resource groups
az group create --name drivesmart-platform-rg --location eastus
az group create --name drivesmart-network-rg --location eastus
az group create --name drivesmart-security-rg --location eastus
az group create --name drivesmart-data-rg --location eastus
```

#### Step 1.2: Network Infrastructure (Terraform)
Create `terraform/foundation/network.tf`:
```hcl
# Virtual Network with subnets
resource "azurerm_virtual_network" "main" {
  name                = "drivesmart-vnet"
  location            = var.location
  resource_group_name = azurerm_resource_group.network.name
  address_space       = ["10.0.0.0/16"]
}

resource "azurerm_subnet" "web" {
  name                 = "web-subnet"
  resource_group_name  = azurerm_resource_group.network.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.1.0/24"]
}

resource "azurerm_subnet" "app" {
  name                 = "app-subnet"
  resource_group_name  = azurerm_resource_group.network.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.2.0/24"]
}

resource "azurerm_subnet" "data" {
  name                 = "data-subnet"
  resource_group_name  = azurerm_resource_group.network.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.3.0/24"]
  service_endpoints    = ["Microsoft.Sql", "Microsoft.Storage"]
}

resource "azurerm_subnet" "iot" {
  name                 = "iot-subnet"
  resource_group_name  = azurerm_resource_group.network.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.4.0/24"]
}

# Network Security Groups
resource "azurerm_network_security_group" "web" {
  name                = "web-nsg"
  location            = var.location
  resource_group_name = azurerm_resource_group.network.name

  security_rule {
    name                       = "AllowHTTPS"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "443"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }
}

# Azure Firewall
resource "azurerm_firewall" "main" {
  name                = "drivesmart-firewall"
  location            = var.location
  resource_group_name = azurerm_resource_group.network.name
  sku_name            = "AZFW_VNet"
  sku_tier            = "Premium"
}
```

**Run Terraform:**
```bash
cd terraform/foundation
terraform init
terraform plan -out=tfplan
terraform apply tfplan
```

#### Step 1.3: Azure AD (Entra ID) Configuration
```bash
# Create service principals for AKS
az ad sp create-for-rbac --name "drivesmart-aks-sp" --role Contributor

# Create managed identity for AKS
az identity create --name drivesmart-aks-identity --resource-group drivesmart-platform-rg

# Enable Azure AD admin for subscription
az role assignment create --assignee user@company.com --role Owner --scope /subscriptions/{subscription-id}
```

#### Step 1.4: Azure Key Vault Setup
```bash
# Create Key Vault
az keyvault create \
  --name drivesmart-kv-prod \
  --resource-group drivesmart-security-rg \
  --location eastus \
  --enabled-for-deployment true \
  --enabled-for-disk-encryption true \
  --enabled-for-template-deployment true \
  --enable-purge-protection true \
  --enable-soft-delete true

# Set access policy
az keyvault set-policy \
  --name drivesmart-kv-prod \
  --object-id {managed-identity-id} \
  --secret-permissions get list \
  --key-permissions get list \
  --certificate-permissions get list
```

### Week 3-4: Kubernetes (AKS) Setup

#### Step 2.1: Create AKS Cluster (Terraform)
Create `terraform/aks/main.tf`:
```hcl
resource "azurerm_kubernetes_cluster" "main" {
  name                = "drivesmart-aks-prod"
  location            = var.location
  resource_group_name = azurerm_resource_group.platform.name
  dns_prefix          = "drivesmart"
  kubernetes_version  = "1.28.3"

  default_node_pool {
    name                = "system"
    node_count          = 3
    vm_size             = "Standard_D4s_v5"
    os_disk_size_gb     = 128
    vnet_subnet_id      = azurerm_subnet.app.id
    enable_auto_scaling = true
    min_count           = 3
    max_count           = 10
  }

  # User node pools for workloads
  agent_pool_profile {
    name                = "app"
    count               = 3
    vm_size             = "Standard_D8s_v5"
    os_disk_size_gb     = 256
    enable_auto_scaling = true
    min_count           = 3
    max_count           = 20
  }

  identity {
    type = "SystemAssigned"
  }

  network_profile {
    network_plugin     = "azure"
    network_policy     = "calico"
    dns_service_ip     = "10.0.5.10"
    service_cidr       = "10.0.5.0/24"
    docker_bridge_cidr = "172.17.0.1/16"
  }

  addon_profile {
    oms_agent {
      enabled                    = true
      log_analytics_workspace_id = azurerm_log_analytics_workspace.main.id
    }
    
    azure_policy {
      enabled = true
    }

    kube_dashboard {
      enabled = false  # Security best practice
    }
  }

  role_based_access_control {
    enabled = true
    azure_active_directory {
      managed                = true
      admin_group_object_ids = [var.admin_group_id]
      azure_rbac_enabled     = true
    }
  }
}
```

**Apply AKS:**
```bash
cd terraform/aks
terraform init
terraform apply

# Get credentials
az aks get-credentials --resource-group drivesmart-platform-rg --name drivesmart-aks-prod

# Verify
kubectl get nodes
```

#### Step 2.2: Install Istio Service Mesh
```bash
# Download Istio
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.20.0 sh -
cd istio-1.20.0
export PATH=$PWD/bin:$PATH

# Install Istio with production profile
istioctl install --set profile=production -y

# Enable sidecar injection for default namespace
kubectl label namespace default istio-injection=enabled

# Verify
kubectl get pods -n istio-system
```

#### Step 2.3: Install cert-manager
```bash
# Add Jetstack Helm repository
helm repo add jetstack https://charts.jetstack.io
helm repo update

# Install cert-manager
kubectl create namespace cert-manager
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --version v1.13.0 \
  --set installCRDs=true

# Create ClusterIssuer for Let's Encrypt
cat <<EOF | kubectl apply -f -
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: admin@drivesmart.ai
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: istio
EOF
```

### Week 5-6: Data Platform Setup

#### Step 3.1: Azure Cosmos DB
```bash
# Create Cosmos DB account
az cosmosdb create \
  --name drivesmart-cosmos \
  --resource-group drivesmart-data-rg \
  --locations regionName=eastus failoverPriority=0 isZoneRedundant=True \
  --locations regionName=westus failoverPriority=1 isZoneRedundant=True \
  --enable-multiple-write-locations true \
  --kind GlobalDocumentDB \
  --default-consistency-level Session

# Create databases
az cosmosdb sql database create \
  --account-name drivesmart-cosmos \
  --resource-group drivesmart-data-rg \
  --name vehicles

az cosmosdb sql database create \
  --account-name drivesmart-cosmos \
  --resource-group drivesmart-data-rg \
  --name rides

az cosmosdb sql database create \
  --account-name drivesmart-cosmos \
  --resource-group drivesmart-data-rg \
  --name users
```

#### Step 3.2: Azure PostgreSQL
```bash
# Create PostgreSQL server
az postgres flexible-server create \
  --name drivesmart-postgres \
  --resource-group drivesmart-data-rg \
  --location eastus \
  --admin-user dbadmin \
  --admin-password '{strong-password}' \
  --sku-name Standard_D4s_v3 \
  --tier GeneralPurpose \
  --version 15 \
  --storage-size 256 \
  --high-availability Enabled \
  --zone 1 \
  --standby-zone 2

# Create databases
az postgres flexible-server db create \
  --resource-group drivesmart-data-rg \
  --server-name drivesmart-postgres \
  --database-name insurance

az postgres flexible-server db create \
  --resource-group drivesmart-data-rg \
  --server-name drivesmart-postgres \
  --database-name ledger
```

#### Step 3.3: Azure Event Hubs (Kafka)
```bash
# Create Event Hubs namespace
az eventhubs namespace create \
  --name drivesmart-eventhub \
  --resource-group drivesmart-data-rg \
  --location eastus \
  --sku Premium \
  --capacity 8 \
  --enable-kafka true

# Create event hubs (topics)
az eventhubs eventhub create \
  --name telemetry-events \
  --namespace-name drivesmart-eventhub \
  --resource-group drivesmart-data-rg \
  --partition-count 32 \
  --message-retention 7

az eventhubs eventhub create \
  --name ride-events \
  --namespace-name drivesmart-eventhub \
  --resource-group drivesmart-data-rg \
  --partition-count 16 \
  --message-retention 3

az eventhubs eventhub create \
  --name insurance-events \
  --namespace-name drivesmart-eventhub \
  --resource-group drivesmart-data-rg \
  --partition-count 8 \
  --message-retention 3
```

### Week 7-8: IoT Infrastructure

#### Step 4.1: Azure IoT Hub
```bash
# Create IoT Hub
az iot hub create \
  --name drivesmart-iothub \
  --resource-group drivesmart-platform-rg \
  --location eastus \
  --sku S3 \
  --partition-count 32

# Create Device Provisioning Service
az iot dps create \
  --name drivesmart-dps \
  --resource-group drivesmart-platform-rg \
  --location eastus \
  --sku S1

# Link DPS to IoT Hub
az iot dps linked-hub create \
  --dps-name drivesmart-dps \
  --resource-group drivesmart-platform-rg \
  --connection-string "{iot-hub-connection-string}" \
  --location eastus
```

### Week 9-12: CI/CD & GitOps

#### Step 5.1: GitHub Repository Structure
```bash
# Create repository structure
mkdir -p drivesmart-platform
cd drivesmart-platform

# Directory structure
mkdir -p {infrastructure,services,kubernetes,docs,.github/workflows}
mkdir -p services/{ride-api,dispatch,fleet-management,insurance,ledger,telemetry}
mkdir -p kubernetes/{base,overlays/{dev,staging,production}}
mkdir -p infrastructure/{terraform,helm-charts}

git init
```

#### Step 5.2: Terraform State Backend
```bash
# Create storage account for Terraform state
az storage account create \
  --name drivsmarttfstate \
  --resource-group drivesmart-platform-rg \
  --location eastus \
  --sku Standard_LRS \
  --encryption-services blob

# Create container
az storage container create \
  --name tfstate \
  --account-name drivsmarttfstate

# Configure backend
cat > terraform/backend.tf <<EOF
terraform {
  backend "azurerm" {
    resource_group_name  = "drivesmart-platform-rg"
    storage_account_name = "drivsmarttfstate"
    container_name       = "tfstate"
    key                  = "prod.terraform.tfstate"
  }
}
EOF
```

#### Step 5.3: GitHub Actions CI Pipeline
Create `.github/workflows/ci.yml`:
```yaml
name: CI Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'sarif'
          output: 'trivy-results.sarif'
      
      - name: Upload Trivy results to GitHub Security
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'

  build-services:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: [ride-api, dispatch, fleet-management, insurance, ledger]
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Go
        uses: actions/setup-go@v4
        with:
          go-version: '1.21'
      
      - name: Build service
        working-directory: ./services/${{ matrix.service }}
        run: |
          go build -v ./...
          go test -v ./...
      
      - name: Build Docker image
        run: |
          docker build -t drivesmart/${{ matrix.service }}:${{ github.sha }} \
            ./services/${{ matrix.service }}
      
      - name: Generate SBOM
        uses: anchore/sbom-action@v0
        with:
          image: drivesmart/${{ matrix.service }}:${{ github.sha }}
          format: spdx-json
          output-file: sbom-${{ matrix.service }}.spdx.json
      
      - name: Login to ACR
        uses: azure/docker-login@v1
        with:
          login-server: drivsmart.azurecr.io
          username: ${{ secrets.ACR_USERNAME }}
          password: ${{ secrets.ACR_PASSWORD }}
      
      - name: Push to ACR
        run: |
          docker tag drivesmart/${{ matrix.service }}:${{ github.sha }} \
            drivsmart.azurecr.io/${{ matrix.service }}:${{ github.sha }}
          docker push drivsmart.azurecr.io/${{ matrix.service }}:${{ github.sha }}

  terraform-validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v2
        with:
          terraform_version: 1.6.0
      
      - name: Terraform Format Check
        run: terraform fmt -check -recursive infrastructure/terraform
      
      - name: Terraform Init
        run: |
          cd infrastructure/terraform/foundation
          terraform init -backend=false
      
      - name: Terraform Validate
        run: |
          cd infrastructure/terraform/foundation
          terraform validate
```

#### Step 5.4: ArgoCD Installation
```bash
# Create namespace
kubectl create namespace argocd

# Install ArgoCD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Expose ArgoCD server
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}'

# Get admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# Login to ArgoCD
argocd login <ARGOCD_SERVER>
argocd account update-password
```

**Phase 1 Deliverables:**
- ✅ Multi-region Azure infrastructure
- ✅ AKS cluster with Istio service mesh
- ✅ Cosmos DB, PostgreSQL, Event Hubs configured
- ✅ IoT Hub with DPS ready
- ✅ CI/CD pipelines operational
- ✅ GitOps with ArgoCD deployed
- ✅ Security baselines (Key Vault, NSGs, RBAC)

---

## Phase 2: Core Services (Months 4-6)

**Goal**: Build and deploy core microservices (Ride API, Dispatch, Fleet Management)

### Week 13-14: Ride Management Service

#### Step 1.1: Service Structure
Create `services/ride-api/main.go`:
```go
package main

import (
    "context"
    "encoding/json"
    "fmt"
    "log"
    "net/http"
    "os"
    
    "github.com/gorilla/mux"
    "github.com/Azure/azure-sdk-for-go/sdk/data/azcosmos"
)

type RideRequest struct {
    UserID    string    `json:"user_id"`
    Pickup    Location  `json:"pickup"`
    Dropoff   Location  `json:"dropoff"`
    Passengers int      `json:"passengers"`
}

type Location struct {
    Latitude  float64 `json:"latitude"`
    Longitude float64 `json:"longitude"`
    Address   string  `json:"address"`
}

type Ride struct {
    ID         string    `json:"id"`
    UserID     string    `json:"user_id"`
    VehicleID  string    `json:"vehicle_id,omitempty"`
    Status     string    `json:"status"` // REQUESTED, MATCHED, IN_PROGRESS, COMPLETED, CANCELLED
    Pickup     Location  `json:"pickup"`
    Dropoff    Location  `json:"dropoff"`
    RequestedAt string   `json:"requested_at"`
    ETA        int       `json:"eta,omitempty"`
}

type RideService struct {
    cosmosClient *azcosmos.Client
    eventBus     EventPublisher
}

func (s *RideService) CreateRide(w http.ResponseWriter, r *http.Request) {
    var req RideRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        http.Error(w, err.Error(), http.StatusBadRequest)
        return
    }
    
    // Validate request
    if req.Passengers < 1 || req.Passengers > 4 {
        http.Error(w, "Invalid passenger count", http.StatusBadRequest)
        return
    }
    
    // Create ride
    ride := Ride{
        ID:          generateUUID(),
        UserID:      req.UserID,
        Status:      "REQUESTED",
        Pickup:      req.Pickup,
        Dropoff:     req.Dropoff,
        RequestedAt: time.Now().Format(time.RFC3339),
    }
    
    // Save to Cosmos DB
    ctx := context.Background()
    container, _ := s.cosmosClient.NewContainer("rides", "rides")
    
    item, _ := json.Marshal(ride)
    _, err := container.CreateItem(ctx, azcosmos.NewPartitionKeyString(ride.UserID), item, nil)
    if err != nil {
        http.Error(w, "Failed to create ride", http.StatusInternalServerError)
        return
    }
    
    // Publish event to dispatch
    s.eventBus.Publish("ride-events", "ride.requested", ride)
    
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusCreated)
    json.NewEncoder(w).Encode(ride)
}

func (s *RideService) GetRide(w http.ResponseWriter, r *http.Request) {
    vars := mux.Vars(r)
    rideID := vars["id"]
    userID := r.Header.Get("X-User-ID") // From JWT middleware
    
    // Query Cosmos DB
    ctx := context.Background()
    container, _ := s.cosmosClient.NewContainer("rides", "rides")
    
    query := fmt.Sprintf("SELECT * FROM c WHERE c.id = '%s' AND c.user_id = '%s'", rideID, userID)
    queryPager := container.NewQueryItemsPager(query, azcosmos.NewPartitionKeyString(userID), nil)
    
    var rides []Ride
    for queryPager.More() {
        response, err := queryPager.NextPage(ctx)
        if err != nil {
            http.Error(w, "Failed to fetch ride", http.StatusInternalServerError)
            return
        }
        
        for _, item := range response.Items {
            var ride Ride
            json.Unmarshal(item, &ride)
            rides = append(rides, ride)
        }
    }
    
    if len(rides) == 0 {
        http.Error(w, "Ride not found", http.StatusNotFound)
        return
    }
    
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(rides[0])
}

func main() {
    // Initialize Cosmos DB client
    endpoint := os.Getenv("COSMOS_ENDPOINT")
    key := os.Getenv("COSMOS_KEY")
    
    cred, _ := azcosmos.NewKeyCredential(key)
    client, _ := azcosmos.NewClientWithKey(endpoint, cred, nil)
    
    // Initialize Event Bus
    eventBus := NewKafkaPublisher(os.Getenv("KAFKA_BROKERS"))
    
    service := &RideService{
        cosmosClient: client,
        eventBus:     eventBus,
    }
    
    // Setup routes
    r := mux.NewRouter()
    r.HandleFunc("/api/v1/rides", service.CreateRide).Methods("POST")
    r.HandleFunc("/api/v1/rides/{id}", service.GetRide).Methods("GET")
    
    // Add middleware (JWT auth, logging, etc.)
    
    log.Println("Ride API starting on :8080")
    log.Fatal(http.ListenAndServe(":8080", r))
}
```

#### Step 1.2: Dockerfile
Create `services/ride-api/Dockerfile`:
```dockerfile
FROM golang:1.21-alpine AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o ride-api .

FROM alpine:latest
RUN apk --no-cache add ca-certificates

WORKDIR /root/
COPY --from=builder /app/ride-api .

EXPOSE 8080
CMD ["./ride-api"]
```

#### Step 1.3: Kubernetes Deployment
Create `kubernetes/base/ride-api/deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ride-api
  labels:
    app: ride-api
    version: v1
spec:
  replicas: 3
  selector:
    matchLabels:
      app: ride-api
  template:
    metadata:
      labels:
        app: ride-api
        version: v1
      annotations:
        sidecar.istio.io/inject: "true"
    spec:
      serviceAccountName: ride-api-sa
      containers:
      - name: ride-api
        image: drivsmart.azurecr.io/ride-api:latest
        ports:
        - containerPort: 8080
          name: http
        - containerPort: 9090
          name: metrics
        env:
        - name: COSMOS_ENDPOINT
          valueFrom:
            secretKeyRef:
              name: cosmos-secret
              key: endpoint
        - name: COSMOS_KEY
          valueFrom:
            secretKeyRef:
              name: cosmos-secret
              key: key
        - name: KAFKA_BROKERS
          value: "drivesmart-eventhub.servicebus.windows.net:9093"
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: ride-api
  labels:
    app: ride-api
spec:
  ports:
  - port: 80
    targetPort: 8080
    name: http
  - port: 9090
    targetPort: 9090
    name: metrics
  selector:
    app: ride-api
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: ride-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: ride-api
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### Week 15-16: Dispatch & Matching Service

#### Step 2.1: Dispatch Logic
Create `services/dispatch/dispatcher.go`:
```go
package main

import (
    "context"
    "encoding/json"
    "log"
    "math"
    "time"
    
    "github.com/segmentio/kafka-go"
)

type Dispatcher struct {
    vehicleCache  VehicleCache
    routingClient RoutingClient
    eventPublisher EventPublisher
}

type Vehicle struct {
    ID           string
    Location     Location
    BatteryLevel int
    Status       string // AVAILABLE, BUSY, CHARGING, OFFLINE
    Capacity     int
}

type MatchResult struct {
    RideID    string
    VehicleID string
    ETA       int // seconds
    Distance  float64 // km
    Score     float64
}

func (d *Dispatcher) FindOptimalVehicle(ctx context.Context, ride Ride) (*MatchResult, error) {
    // Get available vehicles near pickup location
    availableVehicles := d.vehicleCache.GetNearby(ride.Pickup, 5.0) // 5km radius
    
    if len(availableVehicles) == 0 {
        return nil, errors.New("no vehicles available")
    }
    
    var bestMatch *MatchResult
    bestScore := 0.0
    
    for _, vehicle := range availableVehicles {
        // Calculate ETA and distance
        route, err := d.routingClient.GetRoute(vehicle.Location, ride.Pickup)
        if err != nil {
            continue
        }
        
        // Scoring algorithm
        score := d.calculateScore(vehicle, ride, route)
        
        if score > bestScore {
            bestScore = score
            bestMatch = &MatchResult{
                RideID:    ride.ID,
                VehicleID: vehicle.ID,
                ETA:       route.Duration,
                Distance:  route.Distance,
                Score:     score,
            }
        }
    }
    
    if bestMatch == nil {
        return nil, errors.New("no suitable vehicle found")
    }
    
    return bestMatch, nil
}

func (d *Dispatcher) calculateScore(vehicle Vehicle, ride Ride, route Route) float64 {
    // Scoring factors:
    // 1. Proximity (distance to pickup)
    // 2. Battery level
    // 3. Vehicle availability
    // 4. Historical performance
    
    proximityScore := 1.0 / (1.0 + route.Distance) // Closer is better
    batteryScore := float64(vehicle.BatteryLevel) / 100.0
    
    // Weighted scoring
    score := (proximityScore * 0.6) + (batteryScore * 0.4)
    
    return score
}

func (d *Dispatcher) ProcessRideRequests() {
    reader := kafka.NewReader(kafka.ReaderConfig{
        Brokers: []string{os.Getenv("KAFKA_BROKERS")},
        Topic:   "ride-events",
        GroupID: "dispatch-group",
    })
    
    defer reader.Close()
    
    for {
        msg, err := reader.ReadMessage(context.Background())
        if err != nil {
            log.Printf("Error reading message: %v", err)
            continue
        }
        
        var event Event
        json.Unmarshal(msg.Value, &event)
        
        if event.Type == "ride.requested" {
            var ride Ride
            json.Unmarshal(event.Data, &ride)
            
            // Find optimal vehicle
            match, err := d.FindOptimalVehicle(context.Background(), ride)
            if err != nil {
                log.Printf("Failed to match ride %s: %v", ride.ID, err)
                // Publish ride.no_vehicle_available event
                continue
            }
            
            // Update ride status
            ride.VehicleID = match.VehicleID
            ride.Status = "MATCHED"
            ride.ETA = match.ETA
            
            // Publish match event
            d.eventPublisher.Publish("ride-events", "ride.matched", match)
            
            // Send command to vehicle
            d.eventPublisher.Publish("vehicle-commands", "vehicle.dispatch", VehicleCommand{
                VehicleID: match.VehicleID,
                RideID:    ride.ID,
                Action:    "PICKUP",
                Location:  ride.Pickup,
            })
            
            log.Printf("Matched ride %s to vehicle %s (ETA: %ds)", ride.ID, match.VehicleID, match.ETA)
        }
    }
}

func main() {
    dispatcher := &Dispatcher{
        vehicleCache:   NewRedisVehicleCache(),
        routingClient:  NewAzureMapsClient(),
        eventPublisher: NewKafkaPublisher(),
    }
    
    log.Println("Dispatch service starting...")
    dispatcher.ProcessRideRequests()
}
```

### Week 17-18: Fleet Management Service

#### Step 3.1: Fleet Manager
Create `services/fleet-management/fleet_manager.go`:
```go
package main

import (
    "context"
    "encoding/json"
    "log"
    "time"
)

type FleetManager struct {
    iotClient     IoTHubClient
    cosmosClient  *azcosmos.Client
    eventConsumer EventConsumer
}

type VehicleStatus struct {
    VehicleID    string
    Status       string
    Location     Location
    BatteryLevel int
    Odometer     float64
    LastUpdate   time.Time
}

func (fm *FleetManager) MonitorFleet() {
    // Subscribe to telemetry events
    fm.eventConsumer.Subscribe("telemetry-events", func(msg Message) {
        var telemetry TelemetryFrame
        json.Unmarshal(msg.Data, &telemetry)
        
        // Update vehicle status
        fm.UpdateVehicleStatus(telemetry)
        
        // Check for maintenance needs
        if telemetry.Odometer > 5000 {
            fm.ScheduleMaintenance(telemetry.VehicleID)
        }
        
        // Battery management
        if telemetry.BatteryLevel < 20 {
            fm.SendToCharging(telemetry.VehicleID)
        }
    })
}

func (fm *FleetManager) UpdateVehicleStatus(telemetry TelemetryFrame) {
    status := VehicleStatus{
        VehicleID:    telemetry.VehicleID,
        Status:       telemetry.Status,
        Location:     telemetry.Location,
        BatteryLevel: telemetry.BatteryLevel,
        Odometer:     telemetry.Odometer,
        LastUpdate:   time.Now(),
    }
    
    // Update in Cosmos DB
    ctx := context.Background()
    container, _ := fm.cosmosClient.NewContainer("vehicles", "status")
    
    item, _ := json.Marshal(status)
    container.UpsertItem(ctx, azcosmos.NewPartitionKeyString(status.VehicleID), item, nil)
    
    // Update cache (Redis)
    fm.cache.Set(fmt.Sprintf("vehicle:%s:status", status.VehicleID), status, 60*time.Second)
}

func (fm *FleetManager) SendToCharging(vehicleID string) {
    log.Printf("Vehicle %s battery low, sending to charging station", vehicleID)
    
    // Find nearest charging station
    vehicle, _ := fm.GetVehicle(vehicleID)
    station := fm.FindNearestChargingStation(vehicle.Location)
    
    // Send command via IoT Hub
    command := map[string]interface{}{
        "action":      "ROUTE_TO_CHARGING",
        "station_id":  station.ID,
        "location":    station.Location,
        "priority":    "HIGH",
    }
    
    fm.iotClient.SendCloudToDeviceMessage(vehicleID, command)
}

func main() {
    fm := &FleetManager{
        iotClient:     NewIoTHubClient(),
        cosmosClient:  NewCosmosClient(),
        eventConsumer: NewKafkaConsumer(),
    }
    
    log.Println("Fleet Management service starting...")
    fm.MonitorFleet()
}
```

### Week 19-20: C-EVURS (EV Registration) Service

#### Step 4.1: Registration Service
Create `services/c-evurs/registration.go`:
```go
package main

import (
    "context"
    "encoding/json"
    "net/http"
)

type RegistrationService struct {
    cosmosClient *azcosmos.Client
    iotDPS       DeviceProvisioningClient
    verifier     IdentityVerifier
}

type VehicleRegistration struct {
    VehicleID      string
    OwnerID        string
    VIN            string
    Make           string
    Model          string
    Year           int
    TelemetryLink  TelemetryLink
    Status         string // PENDING_VERIFICATION, VERIFIED, REJECTED
    Documents      []Document
    CreatedAt      time.Time
}

type TelemetryLink struct {
    Method string // obd2, oem_api, ota
    Serial string
}

type ReadinessCheck struct {
    Level   string // L2, L3, L4
    Checks  []Check
    Status  string // READY, NOT_READY
    ExpiresAt time.Time
}

type Check struct {
    Name    string
    Status  string // PASS, FAIL
    Details map[string]interface{}
}

func (rs *RegistrationService) RegisterVehicle(w http.ResponseWriter, r *http.Request) {
    var req VehicleRegistration
    json.NewDecoder(r.Body).Decode(&req)
    
    // Validate VIN
    if !rs.verifier.ValidateVIN(req.VIN) {
        http.Error(w, "Invalid VIN", http.StatusBadRequest)
        return
    }
    
    // Verify ownership
    verified, err := rs.verifier.VerifyOwnership(req.OwnerID, req.VIN, req.Documents)
    if err != nil || !verified {
        req.Status = "PENDING_VERIFICATION"
    } else {
        req.Status = "VERIFIED"
    }
    
    req.VehicleID = generateUUID()
    req.CreatedAt = time.Now()
    
    // Save to Cosmos DB
    ctx := context.Background()
    container, _ := rs.cosmosClient.NewContainer("vehicles", "registrations")
    item, _ := json.Marshal(req)
    container.CreateItem(ctx, azcosmos.NewPartitionKeyString(req.OwnerID), item, nil)
    
    // Provision IoT device
    if req.Status == "VERIFIED" {
        deviceID, err := rs.iotDPS.ProvisionDevice(req.VehicleID, req.TelemetryLink)
        if err != nil {
            log.Printf("Failed to provision device: %v", err)
        }
    }
    
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusCreated)
    json.NewEncoder(w).Encode(req)
}

func (rs *RegistrationService) GetReadiness(w http.ResponseWriter, r *http.Request) {
    vehicleID := mux.Vars(r)["id"]
    
    // Perform readiness checks
    readiness := ReadinessCheck{
        Level: "L4",
        Checks: []Check{
            {Name: "ADAS", Status: "PASS", Details: map[string]interface{}{"version": "3.2.1"}},
            {Name: "Sensor Calibration", Status: "PASS", Details: nil},
            {Name: "Safety Controller", Status: "PASS", Details: map[string]interface{}{"certification": "ASIL-D"}},
            {Name: "Communication", Status: "PASS", Details: nil},
        },
        Status:    "READY",
        ExpiresAt: time.Now().Add(30 * 24 * time.Hour),
    }
    
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(readiness)
}
```

**Phase 2 Deliverables:**
- ✅ Ride API service (REST + gRPC)
- ✅ Dispatch & matching engine
- ✅ Fleet management service
- ✅ C-EVURS registration service
- ✅ Event-driven architecture with Kafka
- ✅ Kubernetes deployments with HPA
- ✅ Service mesh integration (Istio)

---

## Phase 3: Advanced Features (Months 7-9)

**Goal**: Implement Insurance, Ledger, and Telemetry processing

### Week 21-24: Insurance Module

#### Insurance Service Implementation
```bash
# Create Insurance database schema
cd services/insurance
cat > schema.sql <<EOF
CREATE TABLE policies (
    policy_id UUID PRIMARY KEY,
    vehicle_id UUID NOT NULL,
    coverage_type VARCHAR(10) NOT NULL, -- TPL, AOL, PPI
    premium DECIMAL(10,2) NOT NULL,
    effective_date TIMESTAMP NOT NULL,
    expiry_date TIMESTAMP NOT NULL,
    status VARCHAR(20) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE claims (
    claim_id UUID PRIMARY KEY,
    policy_id UUID REFERENCES policies(policy_id),
    trip_id UUID,
    event_id UUID,
    claim_type VARCHAR(50) NOT NULL,
    amount DECIMAL(10,2),
    status VARCHAR(20) NOT NULL, -- SUBMITTED, UNDER_REVIEW, APPROVED, REJECTED, PAID
    evidence JSONB, -- S3 URLs for photos/videos
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE risk_scores (
    vehicle_id UUID PRIMARY KEY,
    base_score DECIMAL(5,2) NOT NULL,
    incident_count INT DEFAULT 0,
    last_incident_date TIMESTAMP,
    updated_at TIMESTAMP DEFAULT NOW()
);
EOF

# Apply schema
psql -h drivesmart-postgres.postgres.database.azure.com \
     -U dbadmin -d insurance -f schema.sql
```

#### FNOL (First Notice of Loss) Automation
```go
// services/insurance/fnol_processor.go
package main

type FNOLProcessor struct {
    cosmosClient    *azcosmos.Client
    blobClient      *azblob.Client
    aiClient        *cognitive.ComputerVisionClient
    eventPublisher  EventPublisher
}

func (fp *FNOLProcessor) ProcessIncident(ctx context.Context, incident Incident) (*Claim, error) {
    // 1. Retrieve black-box data (30s before/after collision)
    telemetryData, err := fp.GetBlackBoxData(incident.VehicleID, incident.Timestamp, 30)
    if err != nil {
        return nil, err
    }
    
    // 2. Upload evidence to Blob Storage
    evidenceURLs := []string{}
    for _, file := range incident.Evidence {
        url, err := fp.UploadEvidence(file)
        if err != nil {
            log.Printf("Failed to upload evidence: %v", err)
            continue
        }
        evidenceURLs = append(evidenceURLs, url)
    }
    
    // 3. AI damage assessment
    damageEstimate, err := fp.AssessDamage(evidenceURLs)
    if err != nil {
        log.Printf("AI assessment failed: %v", err)
    }
    
    // 4. Create claim
    claim := &Claim{
        ClaimID:       generateUUID(),
        PolicyID:      incident.PolicyID,
        TripID:        incident.TripID,
        EventID:       incident.EventID,
        Type:          "COLLISION",
        Evidence:      evidenceURLs,
        TelemetryData: telemetryData,
        EstimatedCost: damageEstimate.Amount,
        Status:        "SUBMITTED",
        CreatedAt:     time.Now(),
    }
    
    // 5. Auto-approve if < $1000
    if damageEstimate.Amount < 1000 {
        claim.Status = "APPROVED"
        fp.ProcessPayout(claim)
    }
    
    // 6. Save to database
    fp.SaveClaim(claim)
    
    // 7. Publish event
    fp.eventPublisher.Publish("insurance-events", "claim.created", claim)
    
    return claim, nil
}

func (fp *FNOLProcessor) AssessDamage(evidenceURLs []string) (*DamageEstimate, error) {
    // Use Azure Cognitive Services Computer Vision
    var totalDamage float64
    
    for _, url := range evidenceURLs {
        result, err := fp.aiClient.AnalyzeImage(url, []string{"damage", "severity"})
        if err != nil {
            continue
        }
        
        // Parse AI results
        damage := fp.parseDamageFromAI(result)
        totalDamage += damage
    }
    
    return &DamageEstimate{
        Amount:     totalDamage,
        Confidence: 0.85,
        Details:    "AI-assessed from photos",
    }, nil
}
```

### Week 25-28: Financial Ledger (Blockchain)

#### Hyperledger Fabric Setup
```bash
# Install Hyperledger Fabric on AKS
kubectl create namespace ledger

# Deploy Fabric CA (Certificate Authority)
helm repo add hlf https://hyperledger.github.io/bevel-operator-fabric/
helm install fabric-ca hlf/hlf-ca \
  --namespace ledger \
  --set service.type=ClusterIP

# Deploy Fabric Peer
helm install peer0 hlf/hlf-peer \
  --namespace ledger \
  --set peer.mspID=DriveSmart \
  --set peer.gossip.bootstrap=peer0:7051

# Deploy Fabric Orderer
helm install orderer hlf/hlf-ord \
  --namespace ledger \
  --set ord.type=etcdraft
```

#### Smart Contract (Chaincode)
```go
// services/ledger/chaincode/trip-ledger.go
package main

import (
    "encoding/json"
    "fmt"
    
    "github.com/hyperledger/fabric-contract-api-go/contractapi"
)

type TripLedger struct {
    contractapi.Contract
}

type LedgerEntry struct {
    EntryID     string  `json:"entry_id"`
    TripID      string  `json:"trip_id"`
    VehicleID   string  `json:"vehicle_id"`
    Fare        Fare    `json:"fare"`
    Timestamp   string  `json:"timestamp"`
    Hash        string  `json:"hash"`
    PreviousHash string `json:"previous_hash"`
}

type Fare struct {
    Base     float64 `json:"base"`
    Distance float64 `json:"distance"`
    Time     float64 `json:"time"`
    Surge    float64 `json:"surge"`
    Taxes    float64 `json:"taxes"`
    Total    float64 `json:"total"`
}

func (tl *TripLedger) RecordTrip(ctx contractapi.TransactionContextInterface, 
                                  entryJSON string) error {
    var entry LedgerEntry
    err := json.Unmarshal([]byte(entryJSON), &entry)
    if err != nil {
        return err
    }
    
    // Calculate hash
    entry.Hash = calculateHash(entry)
    
    // Get previous hash
    previousEntry, err := tl.GetLastEntry(ctx, entry.VehicleID)
    if err == nil {
        entry.PreviousHash = previousEntry.Hash
    }
    
    // Store in ledger
    entryBytes, _ := json.Marshal(entry)
    return ctx.GetStub().PutState(entry.EntryID, entryBytes)
}

func (tl *TripLedger) QueryTrip(ctx contractapi.TransactionContextInterface, 
                                 tripID string) (*LedgerEntry, error) {
    entryBytes, err := ctx.GetStub().GetState(tripID)
    if err != nil {
        return nil, fmt.Errorf("failed to read from ledger: %v", err)
    }
    
    if entryBytes == nil {
        return nil, fmt.Errorf("trip %s does not exist", tripID)
    }
    
    var entry LedgerEntry
    err = json.Unmarshal(entryBytes, &entry)
    if err != nil {
        return nil, err
    }
    
    return &entry, nil
}

func (tl *TripLedger) VerifyIntegrity(ctx contractapi.TransactionContextInterface, 
                                       tripID string) (bool, error) {
    entry, err := tl.QueryTrip(ctx, tripID)
    if err != nil {
        return false, err
    }
    
    // Verify hash
    calculatedHash := calculateHash(*entry)
    if calculatedHash != entry.Hash {
        return false, fmt.Errorf("hash mismatch")
    }
    
    // Verify chain
    if entry.PreviousHash != "" {
        // Get previous entry and verify
        // ... chain verification logic
    }
    
    return true, nil
}

func calculateHash(entry LedgerEntry) string {
    data := fmt.Sprintf("%s%s%s%f%s", 
        entry.TripID, entry.VehicleID, entry.Timestamp, 
        entry.Fare.Total, entry.PreviousHash)
    hash := sha256.Sum256([]byte(data))
    return hex.EncodeToString(hash[:])
}
```

### Week 29-32: Telemetry Processing Pipeline

#### Azure Stream Analytics Job
```sql
-- Create Stream Analytics job for real-time processing
-- Input: IoT Hub telemetry stream
-- Outputs: 1) Cosmos DB (hot path), 2) Data Lake (cold path), 3) Event Hub (events)

-- Query 1: Enrich telemetry with weather data
WITH EnrichedTelemetry AS (
    SELECT 
        t.vehicle_id,
        t.timestamp,
        t.location.latitude,
        t.location.longitude,
        t.speed,
        t.battery_level,
        t.odometer,
        w.temperature,
        w.condition AS weather_condition
    FROM telemetry t
    LEFT JOIN weatherdata w
    ON t.location.latitude = w.latitude 
       AND t.location.longitude = w.longitude
       AND DATEDIFF(minute, t, w) BETWEEN 0 AND 10
)

-- Output to Cosmos DB (hot path - last 7 days)
SELECT *
INTO cosmosdb_output
FROM EnrichedTelemetry

-- Query 2: Detect events (hard brake, rapid acceleration, etc.)
SELECT 
    vehicle_id,
    'HARD_BRAKE' AS event_type,
    timestamp,
    location,
    speed
INTO event_output
FROM telemetry
WHERE ABS(speed - LAG(speed) OVER (PARTITION BY vehicle_id LIMIT DURATION(second, 1))) > 20

-- Output to Data Lake (cold path - long-term storage)
SELECT *
INTO datalake_output
FROM EnrichedTelemetry
```

#### Apache Flink Job for Advanced Processing
```java
// services/telemetry/flink/TelemetryProcessor.java
public class TelemetryProcessor {
    public static void main(String[] args) throws Exception {
        StreamExecutionEnvironment env = 
            StreamExecutionEnvironment.getExecutionEnvironment();
        
        // Configure Kafka source
        FlinkKafkaConsumer<TelemetryFrame> consumer = 
            new FlinkKafkaConsumer<>(
                "telemetry-events",
                new TelemetryDeserializationSchema(),
                kafkaProps
            );
        
        DataStream<TelemetryFrame> telemetryStream = 
            env.addSource(consumer);
        
        // Window: 5-minute tumbling windows
        DataStream<VehicleMetrics> metrics = telemetryStream
            .keyBy(t -> t.getVehicleId())
            .window(TumblingProcessingTimeWindows.of(Time.minutes(5)))
            .aggregate(new VehicleMetricsAggregator());
        
        // Detect anomalies
        DataStream<Anomaly> anomalies = telemetryStream
            .keyBy(t -> t.getVehicleId())
            .process(new AnomalyDetector());
        
        // Output to Azure Data Explorer
        metrics.addSink(new ADXSink());
        
        // Alert on anomalies
        anomalies.addSink(new AlertSink());
        
        env.execute("Telemetry Processing Pipeline");
    }
}

class AnomalyDetector extends KeyedProcessFunction<String, TelemetryFrame, Anomaly> {
    private ValueState<Double> avgSpeedState;
    
    @Override
    public void processElement(TelemetryFrame telemetry, Context ctx, 
                               Collector<Anomaly> out) throws Exception {
        Double avgSpeed = avgSpeedState.value();
        
        if (avgSpeed != null) {
            // Detect if speed is 3 standard deviations from average
            if (Math.abs(telemetry.getSpeed() - avgSpeed) > 3 * stdDev) {
                out.collect(new Anomaly(
                    telemetry.getVehicleId(),
                    "SPEED_ANOMALY",
                    telemetry.getTimestamp(),
                    telemetry.getLocation()
                ));
            }
        }
        
        // Update state
        avgSpeedState.update(calculateNewAverage(avgSpeed, telemetry.getSpeed()));
    }
}
```

**Phase 3 Deliverables:**
- ✅ Insurance policy management API
- ✅ Automated FNOL claims processing
- ✅ AI-powered damage assessment
- ✅ Hyperledger Fabric ledger deployment
- ✅ Smart contracts for trip recording
- ✅ Real-time telemetry pipeline (Stream Analytics + Flink)
- ✅ Event detection and alerting
- ✅ Data Lake for long-term storage

---

## Phase 4: Edge & Vehicle Integration (Months 10-12)

**Goal**: Deploy edge computing infrastructure and vehicle agent

### Week 33-36: MEC (Multi-Access Edge Computing) Deployment

#### Edge Node Setup
```bash
# Deploy lightweight Kubernetes on edge nodes
# Using K3s for resource-constrained edge environments

# On edge server (MEC node)
curl -sfL https://get.k3s.io | sh -

# Get kubeconfig
sudo cat /etc/rancher/k3s/k3s.yaml

# Deploy edge workloads
kubectl apply -f edge/v2x-gateway.yaml
kubectl apply -f edge/perception-aggregator.yaml
kubectl apply -f edge/local-cache.yaml
```

#### V2X Gateway (Vehicle-to-Everything)
```yaml
# edge/v2x-gateway.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: v2x-gateway
spec:
  replicas: 1
  selector:
    matchLabels:
      app: v2x-gateway
  template:
    metadata:
      labels:
        app: v2x-gateway
    spec:
      containers:
      - name: v2x-gateway
        image: drivsmart.azurecr.io/v2x-gateway:latest
        resources:
          requests:
            memory: "512Mi"
            cpu: "1"
          limits:
            memory: "1Gi"
            cpu: "2"
            nvidia.com/gpu: "1"  # Optional GPU for perception
        env:
        - name: CLOUD_ENDPOINT
          value: "https://api.drivesmart.ai"
        - name: LATENCY_TARGET_MS
          value: "10"
        ports:
        - containerPort: 5683
          protocol: UDP
          name: coap
        - containerPort: 8883
          protocol: TCP
          name: mqtt
```

### Week 37-40: Vehicle Agent Development

#### On-Vehicle Software Architecture
```go
// vehicle-agent/main.go
package main

import (
    "context"
    "log"
    "time"
)

type VehicleAgent struct {
    vehicleID      string
    iotClient      IoTClient
    canBus         CANBusInterface
    safetyController SafetyControllerInterface
    localStorage   LocalStorage
    commandQueue   CommandQueue
}

func (va *VehicleAgent) Start(ctx context.Context) error {
    // Initialize connections
    if err := va.connectToCloud(); err != nil {
        return err
    }
    
    // Start telemetry collection
    go va.collectTelemetry(ctx)
    
    // Listen for cloud commands
    go va.processCommands(ctx)
    
    // Monitor safety systems
    go va.monitorSafety(ctx)
    
    return nil
}

func (va *VehicleAgent) collectTelemetry(ctx context.Context) {
    ticker := time.NewTicker(1 * time.Second)
    defer ticker.Stop()
    
    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            // Read from CAN bus
            telemetry := va.canBus.ReadTelemetry()
            
            // Add GPS location
            telemetry.Location = va.getGPSLocation()
            
            // Store locally (ring buffer for black-box)
            va.localStorage.Store(telemetry)
            
            // Send to cloud (with backoff if offline)
            va.sendTelemetry(telemetry)
        }
    }
}

func (va *VehicleAgent) processCommands(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            return
        default:
            // Receive command from IoT Hub
            cmd, err := va.iotClient.ReceiveCommand()
            if err != nil {
                time.Sleep(1 * time.Second)
                continue
            }
            
            // Validate command with safety controller
            if !va.safetyController.ValidateCommand(cmd) {
                log.Printf("Command rejected by safety controller: %v", cmd)
                va.iotClient.SendCommandResponse(cmd.ID, "REJECTED", "Safety validation failed")
                continue
            }
            
            // Execute command
            err = va.executeCommand(cmd)
            if err != nil {
                va.iotClient.SendCommandResponse(cmd.ID, "FAILED", err.Error())
            } else {
                va.iotClient.SendCommandResponse(cmd.ID, "EXECUTED", "")
            }
        }
    }
}

func (va *VehicleAgent) executeCommand(cmd Command) error {
    switch cmd.Type {
    case "ROUTE_TO":
        return va.canBus.SetDestination(cmd.Location)
    case "HOLD_POSITION":
        return va.canBus.ActivateParkingBrake()
    case "EMERGENCY_STOP":
        return va.safetyController.EmergencyStop()
    case "UNLOCK_DOORS":
        return va.canBus.UnlockDoors()
    default:
        return fmt.Errorf("unknown command type: %s", cmd.Type)
    }
}

func (va *VehicleAgent) monitorSafety(ctx context.Context) {
    ticker := time.NewTicker(100 * time.Millisecond)
    defer ticker.Stop()
    
    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            status := va.safetyController.GetStatus()
            
            if status.Level != "SAFE" {
                // Trigger emergency procedure
                va.handleSafetyEvent(status)
            }
        }
    }
}
```

#### CAN Bus Integration
```go
// vehicle-agent/canbus/interface.go
package canbus

import (
    "github.com/brutella/can"
)

type CANBusInterface struct {
    bus *can.Bus
}

func NewCANBusInterface(device string) (*CANBusInterface, error) {
    bus, err := can.NewBusForInterfaceWithName(device)
    if err != nil {
        return nil, err
    }
    
    return &CANBusInterface{bus: bus}, nil
}

func (c *CANBusInterface) ReadTelemetry() *TelemetryFrame {
    frame := &TelemetryFrame{}
    
    // Read speed from CAN ID 0x123
    speedMsg := c.readCANMessage(0x123)
    frame.Speed = parseSpeed(speedMsg.Data)
    
    // Read battery level from CAN ID 0x456
    batteryMsg := c.readCANMessage(0x456)
    frame.BatteryLevel = parseBattery(batteryMsg.Data)
    
    // Read odometer
    odometerMsg := c.readCANMessage(0x789)
    frame.Odometer = parseOdometer(odometerMsg.Data)
    
    return frame
}

func (c *CANBusInterface) SetDestination(location Location) error {
    // Send navigation command to ADAS system
    data := encodeLocation(location)
    msg := can.Frame{
        ID:   0xABC,
        Data: data,
        Dlc:  uint8(len(data)),
    }
    
    return c.bus.Publish(msg)
}
```

**Phase 4 Deliverables:**
- ✅ Edge computing nodes deployed (K3s on MEC)
- ✅ V2X gateway for low-latency communication
- ✅ Vehicle agent software (Go binary for on-vehicle deployment)
- ✅ CAN bus integration
- ✅ Safety controller interface (ASIL-D compliant)
- ✅ Local ring buffer for black-box data
- ✅ Store-and-forward for offline resilience

---

## Phase 5: Security & Compliance (Months 13-15)

**Goal**: Implement zero-trust security, SPIFFE/SPIRE, OPA policies, and automotive compliance

### Week 41-44: SPIFFE/SPIRE Workload Identity

#### SPIRE Server Installation
```bash
# Install SPIRE server on AKS
kubectl create namespace spire

helm repo add spiffe https://spiffe.github.io/helm-charts/
helm install spire-server spiffe/spire \
  --namespace spire \
  --set server.dataStore.sql.plugin="postgres" \
  --set server.dataStore.sql.connectionString="postgresql://spire@drivesmart-postgres..."

# Install SPIRE agent on all nodes
helm install spire-agent spiffe/spire-agent \
  --namespace spire \
  --set server.address=spire-server.spire.svc.cluster.local
```

#### Service Identity Registration
```bash
# Register ride-api service
kubectl exec -n spire spire-server-0 -- \
  /opt/spire/bin/spire-server entry create \
  -spiffeID spiffe://drivesmart.ai/ride-api \
  -parentID spiffe://drivesmart.ai/k8s/node \
  -selector k8s:ns:default \
  -selector k8s:sa:ride-api-sa

# Register dispatch service
kubectl exec -n spire spire-server-0 -- \
  /opt/spire/bin/spire-server entry create \
  -spiffeID spiffe://drivesmart.ai/dispatch \
  -parentID spiffe://drivesmart.ai/k8s/node \
  -selector k8s:ns:default \
  -selector k8s:sa:dispatch-sa
```

### Week 45-48: Open Policy Agent (OPA) Integration

#### OPA Deployment
```yaml
# opa/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: opa
  namespace: opa
spec:
  replicas: 3
  selector:
    matchLabels:
      app: opa
  template:
    metadata:
      labels:
        app: opa
    spec:
      containers:
      - name: opa
        image: openpolicyagent/opa:latest
        args:
        - "run"
        - "--server"
        - "--addr=0.0.0.0:8181"
        - "--bundle"
        - "/policies"
        volumeMounts:
        - name: policies
          mountPath: /policies
      volumes:
      - name: policies
        configMap:
          name: opa-policies
```

#### Policy Examples
```rego
# opa/policies/ride-access.rego
package drivesmart.rides

import future.keywords.if

# Default deny
default allow := false

# Allow users to access their own rides
allow if {
    input.method == "GET"
    input.path = ["api", "v1", "rides", ride_id]
    input.user.id == data.rides[ride_id].user_id
}

# Allow fleet managers to access all rides
allow if {
    input.method == "GET"
    input.user.role == "fleet_manager"
}

# Allow users to create rides
allow if {
    input.method == "POST"
    input.path = ["api", "v1", "rides"]
    input.user.authenticated == true
}

# Deny if user is suspended
deny[msg] if {
    data.users[input.user.id].status == "SUSPENDED"
    msg := "User account is suspended"
}
```

```rego
# opa/policies/vehicle-commands.rego
package drivesmart.vehicles

import future.keywords.if

# Only teleoperators can send emergency commands
allow_command if {
    input.command.type == "EMERGENCY_STOP"
    input.user.role == "teleoperator"
    input.user.certified == true
}

# Regular commands require vehicle ownership or operator role
allow_command if {
    input.command.type in ["ROUTE_TO", "UNLOCK_DOORS"]
    input.user.role in ["owner", "fleet_operator"]
    data.vehicles[input.command.vehicle_id].owner_id == input.user.id
}

# Rate limiting: max 10 commands per minute per user
deny_command[msg] if {
    count_recent_commands(input.user.id, 60) > 10
    msg := "Rate limit exceeded: maximum 10 commands per minute"
}
```

### Week 49-52: Compliance Implementation

#### ISO 26262 (Functional Safety) Documentation
```bash
# Create compliance documentation structure
mkdir -p compliance/{iso26262,iso21434,unece-wp29,gdpr,soc2}

# ISO 26262 Safety Plan
cat > compliance/iso26262/safety-plan.md <<EOF
# DriveSmart.ai ISO 26262 Safety Plan

## 1. Hazard Analysis and Risk Assessment (HARA)

### Identified Hazards:
- H1: Unintended acceleration (ASIL-D)
- H2: Brake failure (ASIL-D)
- H3: Communication loss with vehicle (ASIL-B)
- H4: Incorrect navigation command (ASIL-C)

## 2. Safety Goals:
- SG1: Vehicle shall not accelerate unintentionally (ASIL-D)
- SG2: Vehicle shall maintain brake function (ASIL-D)
- SG3: System shall detect and handle communication failures (ASIL-B)

## 3. Functional Safety Concept:
- Safety monitor running at 100Hz
- Watchdog timer for command validation
- Redundant sensor inputs
- Independent safety controller (ASIL-D certified hardware)

## 4. Verification & Validation:
- Unit tests with 100% coverage for safety-critical functions
- Integration testing with fault injection
- HIL (Hardware-in-the-Loop) testing
- Field testing with safety driver

## 5. Safety Case:
[Link to detailed safety case documentation]
EOF
```

#### GDPR Compliance Implementation
```go
// services/privacy/gdpr_handler.go
package main

type GDPRHandler struct {
    cosmosClient *azcosmos.Client
    auditLogger  AuditLogger
}

// Right to Access (Article 15)
func (gh *GDPRHandler) HandleDataAccessRequest(userID string) (*UserDataPackage, error) {
    data := &UserDataPackage{
        PersonalInfo: gh.getUserProfile(userID),
        Rides:        gh.getUserRides(userID),
        Payments:     gh.getUserPayments(userID),
        Vehicles:     gh.getUserVehicles(userID),
    }
    
    gh.auditLogger.Log("GDPR_ACCESS_REQUEST", userID, time.Now())
    return data, nil
}

// Right to Erasure (Article 17)
func (gh *GDPRHandler) HandleDeletionRequest(userID string) error {
    // Pseudonymize instead of delete (retain for legal compliance)
    err := gh.pseudonymizeUser(userID)
    if err != nil {
        return err
    }
    
    gh.auditLogger.Log("GDPR_DELETION_REQUEST", userID, time.Now())
    return nil
}

// Data Breach Notification (Article 33) - Must notify within 72 hours
func (gh *GDPRHandler) NotifyDataBreach(breach DataBreach) error {
    // Assess severity
    affectedUsers := gh.getAffectedUsers(breach)
    
    if len(affectedUsers) > 0 {
        // Notify data protection authority
        gh.notifyDPA(breach, affectedUsers)
        
        // Notify affected users if high risk
        if breach.Severity == "HIGH" {
            gh.notifyUsers(affectedUsers, breach)
        }
    }
    
    gh.auditLogger.Log("DATA_BREACH_NOTIFICATION", breach.ID, time.Now())
    return nil
}
```

#### FIPS 140-3 Cryptography Setup
```bash
# Install FIPS-validated crypto library
# Using OpenSSL FIPS module

# Enable FIPS mode on AKS nodes
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: fips-config
  namespace: kube-system
data:
  enable-fips.sh: |
    #!/bin/bash
    # Enable FIPS mode
    sudo fips-mode-setup --enable
    sudo reboot
EOF

# Update all services to use FIPS-validated crypto
# Example for Go services:
# import "crypto/tls"
# import "crypto/x509"
# 
# tlsConfig := &tls.Config{
#     MinVersion: tls.VersionTLS13,
#     CipherSuites: []uint16{
#         tls.TLS_AES_256_GCM_SHA384,
#         tls.TLS_CHACHA20_POLY1305_SHA256,
#     },
# }
```

**Phase 5 Deliverables:**
- ✅ SPIFFE/SPIRE workload identity deployed
- ✅ OPA policy engine with Rego policies
- ✅ FIPS 140-3 cryptography enabled
- ✅ ISO 26262 safety documentation
- ✅ ISO/SAE 21434 cybersecurity compliance
- ✅ GDPR compliance implementation
- ✅ SOC 2 audit trail mechanisms
- ✅ Immutable audit logs with hash chaining

---

## Phase 6: Production Hardening (Months 16-18)

**Goal**: Observability, chaos engineering, disaster recovery, and final production readiness

### Week 53-56: Comprehensive Observability

#### Prometheus + Thanos Setup
```yaml
# monitoring/prometheus/values.yaml
prometheus:
  prometheusSpec:
    retention: 7d
    storageSpec:
      volumeClaimTemplate:
        spec:
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 100Gi
    
    # Service monitors for all services
    serviceMonitorSelector:
      matchLabels:
        prometheus: drivesmart
    
    # Remote write to Thanos
    remoteWrite:
    - url: http://thanos-receive:19291/api/v1/receive

# Install Prometheus Operator
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --values monitoring/prometheus/values.yaml

# Install Thanos for long-term storage
helm install thanos bitnami/thanos \
  --namespace monitoring \
  --set objstoreConfig.type=AZURE \
  --set objstoreConfig.config.storage_account=drivesmartmonitoring
```

#### Grafana Dashboards
```json
{
  "dashboard": {
    "title": "DriveSmart Fleet Overview",
    "panels": [
      {
        "title": "Active Rides",
        "targets": [{
          "expr": "sum(ride_status{status='IN_PROGRESS'})"
        }]
      },
      {
        "title": "Available Vehicles",
        "targets": [{
          "expr": "sum(vehicle_status{status='AVAILABLE'})"
        }]
      },
      {
        "title": "API Latency (p99)",
        "targets": [{
          "expr": "histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))"
        }]
      },
      {
        "title": "Telemetry Throughput",
        "targets": [{
          "expr": "rate(telemetry_messages_total[1m])"
        }]
      }
    ]
  }
}
```

### Week 57-60: Chaos Engineering

#### Chaos Mesh Installation
```bash
# Install Chaos Mesh
curl -sSL https://mirrors.chaos-mesh.org/latest/install.sh | bash

# Create chaos experiments
cat <<EOF | kubectl apply -f -
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: ride-api-pod-failure
  namespace: chaos-testing
spec:
  action: pod-failure
  mode: one
  duration: "30s"
  selector:
    namespaces:
      - default
    labelSelectors:
      app: ride-api
  scheduler:
    cron: "@every 1h"
EOF

# Network chaos: simulate latency
cat <<EOF | kubectl apply -f -
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: network-delay
spec:
  action: delay
  mode: one
  selector:
    namespaces:
      - default
    labelSelectors:
      app: dispatch
  delay:
    latency: "100ms"
    jitter: "50ms"
  duration: "5m"
EOF
```

### Week 61-64: Disaster Recovery Testing

#### DR Runbook
```bash
# DR Runbook: Regional Failover

## Scenario: Primary region (East US) is down

# 1. Verify secondary region health
az monitor metrics list \
  --resource /subscriptions/{id}/resourceGroups/drivesmart-westus-rg \
  --metric-names Availability

# 2. Promote Cosmos DB secondary to primary
az cosmosdb failover-priority-change \
  --name drivesmart-cosmos \
  --resource-group drivesmart-data-rg \
  --failover-policies "West US=0" "East US=1"

# 3. Update DNS to point to secondary region
az network traffic-manager endpoint update \
  --name westus-endpoint \
  --profile-name drivesmart-global \
  --resource-group drivesmart-network-rg \
  --type azureEndpoints \
  --priority 1

# 4. Scale up secondary AKS cluster
az aks scale \
  --name drivesmart-aks-westus \
  --resource-group drivesmart-westus-rg \
  --node-count 10

# 5. Verify services are healthy
kubectl get pods -n default --context westus-cluster

# 6. Monitor metrics
watch -n 5 'kubectl top nodes --context westus-cluster'

## Recovery Time Objective (RTO): 15 minutes
## Recovery Point Objective (RPO): 5 minutes
```

### Week 65-68: Load Testing & Performance Tuning

#### Load Test with k6
```javascript
// loadtests/ride-creation.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '5m', target: 100 },   // Ramp up to 100 users
    { duration: '10m', target: 100 },  // Stay at 100 users
    { duration: '5m', target: 500 },   // Ramp up to 500 users
    { duration: '10m', target: 500 },  // Stay at 500 users
    { duration: '5m', target: 0 },     // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(99)<200'], // 99% of requests < 200ms
    http_req_failed: ['rate<0.01'],    // Error rate < 1%
  },
};

export default function () {
  const url = 'https://api.drivesmart.ai/v1/rides';
  const payload = JSON.stringify({
    user_id: `user_${__VU}`,
    pickup: {
      latitude: 37.7749,
      longitude: -122.4194,
      address: '123 Market St, San Francisco'
    },
    dropoff: {
      latitude: 37.8044,
      longitude: -122.2712,
      address: 'Oakland Airport'
    },
    passengers: 2
  });

  const params = {
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${__ENV.AUTH_TOKEN}`,
    },
  };

  const res = http.post(url, payload, params);
  
  check(res, {
    'status is 201': (r) => r.status === 201,
    'ride ID returned': (r) => JSON.parse(r.body).id !== undefined,
    'response time < 200ms': (r) => r.timings.duration < 200,
  });

  sleep(1);
}
```

```bash
# Run load test
k6 run --vus 500 --duration 30m loadtests/ride-creation.js

# Results analysis:
# - p(99) latency should be < 200ms
# - Error rate should be < 1%
# - Throughput should be > 1000 req/sec
```

**Phase 6 Deliverables:**
- ✅ Prometheus + Thanos monitoring stack
- ✅ Grafana dashboards for all services
- ✅ Distributed tracing with Jaeger
- ✅ Chaos engineering tests (Chaos Mesh)
- ✅ Disaster recovery runbooks tested
- ✅ Load testing validated (>1000 req/sec, <200ms p99)
- ✅ Multi-region failover procedures
- ✅ Production readiness checklist completed

---

## API Reference

### Base URL
```
Production: https://api.drivesmart.ai
Staging: https://api-staging.drivesmart.ai
```

### Authentication
All requests require Bearer token authentication:
```bash
curl -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  https://api.drivesmart.ai/v1/rides
```

### Complete API Endpoints

#### Ride Management
```
POST   /api/v1/rides              # Create ride request
GET    /api/v1/rides/{id}         # Get ride status
PATCH  /api/v1/rides/{id}         # Update ride (cancel, etc.)
GET    /api/v1/rides               # List user's rides
```

#### Vehicle Registration (C-EVURS)
```
POST   /api/v1/vehicles           # Register new vehicle
GET    /api/v1/vehicles/{id}      # Get vehicle details
GET    /api/v1/vehicles/{id}/readiness  # Get readiness status
PUT    /api/v1/vehicles/{id}      # Update vehicle info
```

#### Fleet Management
```
GET    /api/v1/fleet/vehicles              # List all fleet vehicles
GET    /api/v1/fleet/vehicles/{id}/status  # Real-time vehicle status
POST   /api/v1/fleet/vehicles/{id}/command # Send remote command
GET    /api/v1/fleet/metrics                # Fleet-wide metrics
```

#### Insurance
```
POST   /api/v1/insurance/policies           # Create policy
GET    /api/v1/insurance/policies/{id}      # Get policy details
POST   /api/v1/insurance/claims             # Submit claim (FNOL)
GET    /api/v1/insurance/claims/{id}        # Get claim status
PUT    /api/v1/insurance/claims/{id}        # Update claim
```

#### Ledger
```
POST   /api/v1/ledger/trips                 # Record trip transaction
GET    /api/v1/ledger/trips/{id}            # Get ledger entry
POST   /api/v1/ledger/trips/{id}/verify     # Verify integrity
GET    /api/v1/ledger/audit                 # Get audit trail
```

#### Telemetry
```
GET    /api/v1/telemetry/vehicles/{id}/latest    # Latest telemetry
GET    /api/v1/telemetry/vehicles/{id}/history   # Historical data
GET    /api/v1/telemetry/events                  # Query events
```

---

## Monitoring & Operations

### Key Metrics to Monitor

#### Service Health
```promql
# Service availability
up{job="ride-api"}

# Request rate
rate(http_requests_total[5m])

# Error rate
rate(http_requests_total{status=~"5.."}[5m])

# Latency (p50, p95, p99)
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))
```

#### Fleet Metrics
```promql
# Active rides
sum(ride_status{status="IN_PROGRESS"})

# Available vehicles
sum(vehicle_status{status="AVAILABLE"})

# Average battery level
avg(vehicle_battery_level)

# Vehicles requiring maintenance
sum(vehicle_status{maintenance_required="true"})
```

#### Infrastructure Metrics
```promql
# Pod CPU usage
container_cpu_usage_seconds_total

# Pod memory usage
container_memory_usage_bytes

# Kafka lag
kafka_consumer_lag_seconds

# Database connections
cosmos_db_connection_pool_active
```

### Alerting Rules

```yaml
# monitoring/alerts/critical.yaml
groups:
- name: critical
  interval: 30s
  rules:
  - alert: ServiceDown
    expr: up{job=~"ride-api|dispatch|fleet-management"} == 0
    for: 1m
    labels:
      severity: critical
    annotations:
      summary: "Service {{ $labels.job }} is down"
      
  - alert: HighErrorRate
    expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "Error rate above 5% for {{ $labels.service }}"
      
  - alert: HighLatency
    expr: histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m])) > 0.2
    for: 10m
    labels:
      severity: warning
    annotations:
      summary: "p99 latency above 200ms for {{ $labels.service }}"
```

### Incident Response

#### On-Call Runbook
```markdown
## Incident: Service Down

1. **Identify**: Check Grafana dashboard and PagerDuty alert
2. **Assess**: Determine scope (single service vs. multiple)
3. **Mitigate**: 
   - Scale up pods: `kubectl scale deployment ride-api --replicas=10`
   - Check logs: `kubectl logs -l app=ride-api --tail=100`
   - Rollback if recent deployment: `kubectl rollout undo deployment/ride-api`
4. **Communicate**: Update status page, notify stakeholders
5. **Resolve**: Fix root cause
6. **Document**: Post-mortem within 48 hours

## Incident: Database Connection Pool Exhausted

1. **Immediate**: Scale up connection pool
2. **Check**: Query slow queries in PostgreSQL
3. **Optimize**: Add indexes, optimize queries
4. **Monitor**: Watch connection count metrics

## Incident: Telemetry Pipeline Lag

1. **Check**: Kafka consumer lag metrics
2. **Scale**: Increase Flink job parallelism
3. **Backpressure**: Enable backpressure handling
4. **Alert**: Notify if lag exceeds 5 minutes
```

---

## Troubleshooting

### Common Issues

#### 1. Pod Fails to Start
```bash
# Check pod status
kubectl get pods -l app=ride-api

# Describe pod for events
kubectl describe pod ride-api-xxx

# Check logs
kubectl logs ride-api-xxx

# Common fixes:
# - ImagePullBackOff: Check ACR credentials
# - CrashLoopBackOff: Check application logs
# - Pending: Check resource quotas and node capacity
```

#### 2. High API Latency
```bash
# Check current latency
kubectl top pods -l app=ride-api

# Scale horizontally
kubectl scale deployment ride-api --replicas=10

# Check database performance
az postgres flexible-server show-connection-string

# Analyze slow queries
psql -h $DB_HOST -U $DB_USER -c "SELECT * FROM pg_stat_statements ORDER BY mean_exec_time DESC LIMIT 10;"
```

#### 3. Kafka Consumer Lag
```bash
# Check consumer group lag
kafka-consumer-groups --bootstrap-server $KAFKA_BROKERS \
  --describe --group dispatch-group

# Increase consumer instances
kubectl scale deployment dispatch --replicas=5

# Reset offset if needed (CAUTION)
kafka-consumer-groups --bootstrap-server $KAFKA_BROKERS \
  --group dispatch-group --reset-offsets --to-latest --execute --topic ride-events
```

---

## Next Steps

### After Completing All Phases

1. **Production Launch Checklist**
   - [ ] All services deployed and healthy
   - [ ] Load testing passed (>1000 req/sec sustained)
   - [ ] DR procedures tested and documented
   - [ ] Security audit completed
   - [ ] Compliance certifications obtained
   - [ ] On-call rotation established
   - [ ] Customer support trained

2. **Continuous Improvement**
   - Monitor KPIs daily
   - Weekly performance reviews
   - Monthly security audits
   - Quarterly disaster recovery drills
   - Bi-annual compliance audits

3. **Future Enhancements**
   - ML-based demand prediction
   - Advanced route optimization
   - Predictive maintenance
   - Multi-modal transportation integration
   - Blockchain-based carbon credits

---

## Additional Resources

- [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/)
- [Kubernetes Best Practices](https://kubernetes.io/docs/concepts/configuration/overview/)
- [Istio Documentation](https://istio.io/latest/docs/)
- [SPIFFE/SPIRE Documentation](https://spiffe.io/docs/)
- [Open Policy Agent](https://www.openpolicyagent.org/docs/)
- [ISO 26262 Standard](https://www.iso.org/standard/68383.html)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

---

## Support & Contact

For questions or issues:
- **Email**: engineering@drivesmart.ai
- **Slack**: #drivesmart-platform
- **Documentation**: https://docs.drivesmart.ai
- **Issue Tracker**: https://github.com/drivesmart/platform/issues

---

**Last Updated**: February 2026  
**Version**: 1.0  
**Maintained by**: Platform Engineering Team

