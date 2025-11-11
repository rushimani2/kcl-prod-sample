# KCL Production-Ready Sample Project

This project demonstrates a production-grade setup for managing Kubernetes manifests using [KCL](https://kcl-lang.io/).

## Structure

- `kcl.mod/`: KCL module descriptor
- `main.k`: Entry point; imports and renders all modules
- `modules/`: Reusable configuration modules (Deployment, Service, ConfigMap)
- `values.yaml`: Input values for configuration
- `examples/`: Example rendered outputs
- `.github/workflows/ci.yaml`: CI pipeline for validation
- `Dockerfile`: Production container for KCL rendering

## Usage

### Render Kubernetes manifests locally

1. Install [KCL](https://kcl-lang.io/docs/installation).
2. Render manifests:
   ```sh
   kcl run main.k -Y values.yaml
   ```

### Run using Docker

You can also use the supplied Dockerfile for reproducible builds:

```sh
docker build -t kcl-sample .
docker run --rm -v $PWD:/kcl kcl-sample kcl run main.k -Y values.yaml
```

### CI Pipeline

A GitHub Actions workflow is provided in `.github/workflows/ci.yaml`.  
It ensures:
- KCL is installed
- Manifests render successfully (no errors)
- Optionally, YAML lint/check or dry-run deploy steps can be added

---

## Modules

- **Deployment**: Generates a robust Deployment manifest.
- **Service**: Generates Service manifest (NodePort/ClusterIP/LoadBalancer)
- **ConfigMap**: Key/value config for apps

---

## Customization

Fork and modify modules or values as needed!