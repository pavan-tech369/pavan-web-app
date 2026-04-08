# Pavan Web App: End-to-End Microservice Deployment

This project demonstrates a complete DevOps workflow, moving from a local Python development environment to a fully orchestrated Kubernetes cluster.

## Project Overview
The goal of this project was to containerize a Python Flask application and deploy it using industry-standard orchestration tools. This project highlights skills in **Docker**, **Kubernetes**, and **Linux** infrastructure management.

## Tech Stack
* **Language:** Python 3.9 (Flask)
* **Containerization:** Docker
* **Orchestration:** Kubernetes (Minikube)
* **Registry:** Docker Hub
* **Package Manager:** Chocolatey (Windows)

## Architecture
1. **Dockerfile:** Uses a `python:3.9-slim` base image for security and performance.
2. **Kubernetes Deployment:** Manages 2 replicas of the application for high availability.
3. **Kubernetes Service:** A `NodePort` service exposing the app on port `30001`.

## How to Run Locally

### Prerequisites
* Docker Desktop
* Minikube & Kubectl