# KUBERNETES - Deploy Microservices project With Helm Charts

<img src="https://github.com/kubernetes/kubernetes/raw/master/logo/logo.png" width="100">

----

# Overview
The ``Microservices`` Demo is a cloud-native application showcasing an e-commerce website. It consists of a range of services, each encapsulating a key function of the website. These services include a front-end user interface, a product catalog service, a cart service, a checkout service, and others. Each service is built using different programming languages and frameworks, demonstrating the diversity and interoperability of a microservices architecture. The project is designed to illustrate best practices for Kubernetes.

![My Image](home.png)

## Architecture

**Online - shop** is composed of 11 microservices written in different
languages that talk to each other over gRPC.

![My Image](diagram.png)

## What is in this repository

This repository deploys the demo application on Kubernetes with Helm and Helmfile. The application code and container images come from Google Cloud's open-source [Online Boutique (microservices-demo)](https://github.com/GoogleCloudPlatform/microservices-demo); only the Kubernetes packaging here is custom.

- `charts/microservices/`: one generic Helm chart reused by every service (name, image, replicas, ports, environment variables and service type come from a values file).
- `charts/redis/`: a small Helm chart for the Redis instance used by the cart service.
- `values/`: one values file per service (ad, cart, checkout, currency, email, frontend, payment, product catalog, recommendation, shipping).
- `helmfile.yaml`: declares every release, so the whole shop is deployed with a single command.

# Getting Started

To Run this project, please use the following steps

## Running the Project Locally with Minikube

### Prerequisites
- [Minikube](https://minikube.sigs.k8s.io/docs/start/) - A local Kubernetes cluster environment.
- [kubectl](https://kubernetes.io/docs/tasks/tools/) - A CLI tool for Kubernetes.
- [Helmfile](https://github.com/roboll/helmfile) - For deploying applications using Helm.

### Start Minikube
Initialize your local Kubernetes cluster:
```bash
minikube start
```

### Clone the repository
Clone the repository:
```bash
git clone git@github.com:oussamalakhdar/KubeShop-Microservices.git
cd KubeShop-Microservices
```

### Deploy with Helmfile
Synchronize your Kubernetes setup using Helmfile:
```bash
helmfile sync
```

### Access the Application
Retrieve the URL for the frontend service and access it in your browser:
```bash
minikube service frontend
```

### Clean Up
To remove the deployed services, run:
```bash
helmfile delete
```
