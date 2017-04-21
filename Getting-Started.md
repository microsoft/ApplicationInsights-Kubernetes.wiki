# Logging Model

![Logging Model](https://kubernetes.io/images/docs/user-guide/logging/logging-from-application.png)

We use the model from: [Exposing logs directly from the application](https://kubernetes.io/docs/concepts/cluster-administration/logging/).

# Walkthrough
_// The following instructions are subject to be changed._

### Goal
Build an ASP.NET Core application that sends diagnostics data, including Kubernetes properties, to azure protal. The application will be containerized and hosted on Azure Container Service. The cluster in the Azure Container Service will be managed by Kubernetes.

