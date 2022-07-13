Status: DRAFT

Both container id and pod name are useful to telemetry. Due to technical reasons, container id is considered optional when [pod name is provided](#Provide-pod-name).

This post explains why we consider container id optional when pod name is provided in `ApplicationInsights.Kubernetes`.

## Goal for the user experience

For end user, use the following table to quickly check whether manual configuration is needed.

|                        | Linux Container            | Windows Container                                                                                                                                |
| ---------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Single Container Pod   | No manual settings needed. | No manual settings needed.                                                                                                                       |
| Multiple Container Pod | No manual settings needed. | When no manual settings: Container id missing from telemetry. User could choose to set environment variable of `ContainerId` for full telemetry. |

In general, no manual configuration is required. But for multiple Windows container pod, setting up the container id manually will bring the experience on par with other cases. And this page will explain why.

## Use case analysis

* Container Id

    There are 3 major use cases for container id:

    1. as a property on the telemetry that provides container info when it was logged.
    1. when pod name is not provided, used to locate the pod the container is running inside.
    1. used to fetch the container status at the initial stage of the application. Telemetry enhancement will only happen after the container became `Ready`.

* Pod Name

    Pod name by itself is useful in telemetry, and it is also used to find out other information like `Deployment`, `ReplicaSet`, `Node` and so on. Pod Name could also be used to find out the container id when there's only 1 container inside the pod.

All in all, with container id, pod name could always be fetched automatically; With pod name, for single container pod, container id could be found. Otherwise, container id would be missing from telemetry.

## Why is container id considered optional

* The primary consideration for container id to be optional is tech limits. It is a compromise. It is less on the Linux side than on Windows today.

    * To get the container id automatically on Linux, it is a challenge but it is reachable. Refer to [Design for ContainerIdProviders](https://github.com/microsoft/ApplicationInsights-Kubernetes/wiki/Design-for-ContainerIdProviders) for more details.
    * There is NO way to get the container id inside a Windows container.

* An exception: when it is single container pod, once pod is determined, the container id will be decided.

## How does it work when container id wasn't supplied

Assuming Pod name is provided and there are more than 1 containers inside the pod:

* For telemetry: properties will be left out when container id is not there.
* For container status, it will wait until any one of the containers ready before continuing.

## Manually setup container id

* In case of container id really needed for telemetry, it is possible to set an environment variable of `ContainerId` to provide the value. Again, refer to [Design for ContainerIdProviders](https://github.com/microsoft/ApplicationInsights-Kubernetes/wiki/Design-for-ContainerIdProviders) for more details.

## Provide pod name

Comparing to getting `containerId`, getting pod name is easier. It is automatically set and supports overwritten.

* According to [container information](https://kubernetes.io/docs/concepts/containers/container-environment/#container-information), pod name will be set on environment variable of `$HOSTNAME`, and that will be intercept by `ApplicationInsights.Kubernetes`.

    > The hostname of a Container is the name of the Pod in which the Container is running. It is available through the hostname command or the gethostname function call in libc.
    Pod name will be automatically fetched through the environment variable of $HOSTNAME.

* If the user choose to overwrite the value, that is also supported. The user will need to use the environment variable of `$APPINSIGHTS_KUBERNETES_POD_NAME`. The value could be hardcoded or it could come down from the downward API.
    * Refer to [Use Pod fields as values for environment variables 
](https://kubernetes.io/docs/tasks/inject-data-application/environment-variable-expose-pod-information/#use-pod-fields-as-values-for-environment-variables) for how to do it. A quick snippet for example:

        ```
        ...
        env:
        - name: APPINSIGHTS_KUBERNETES_POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        ...
        ```

* When container id exists while no pod name is provided by the ways described before, it will be queried automatically by going over all available pods in the namespace, and match the first one with the container id.

## Algorithm

Based on the description, here's a overview of the algorithm for locating pod name:

[![](https://mermaid.ink/img/pako:eNp9kstugzAQRX9lZHVJpC5bFq3yIICikrSQRQVRZGETrGI7NUZKCvn3GhPUtIvOypq59x6_WpRLQpGLDgofS0gWmQBT0_S1oeoMq4ca8qqpNVVQSAW4quAoCQjMab2DyeQJBsMs9amGQkkOd9PNJozi0A-SeL_azry3yEu8eL9ZL_bR9MUbbPOWY52XNs3aPnvg82WIm1tN997BIt3WFHRJe-XuZtpFHXg31GAdJzZ-0Hg2YfkvZflD-dUwyf71AsbDQlMzcYC5FBozQVU47sW3lqBdykYQK1c0l4qMjOAvYzCEaSStmolCOmDulzNBsB6OSkWJRU45FdpgkIO4mWNGzDu1fUqGjIrTDLlmSbD6yJAz9Dk-JfSkY_Zlp4_3tjJxMSHNsQd4hGmpkFvgqqYOwo2W8VnkyNWqoaNowbD5EPyqunwDx0atAQ)](https://mermaid.live/edit#pako:eNp9kstugzAQRX9lZHVJpC5bFq3yIICikrSQRQVRZGETrGI7NUZKCvn3GhPUtIvOypq59x6_WpRLQpGLDgofS0gWmQBT0_S1oeoMq4ca8qqpNVVQSAW4quAoCQjMab2DyeQJBsMs9amGQkkOd9PNJozi0A-SeL_azry3yEu8eL9ZL_bR9MUbbPOWY52XNs3aPnvg82WIm1tN997BIt3WFHRJe-XuZtpFHXg31GAdJzZ-0Hg2YfkvZflD-dUwyf71AsbDQlMzcYC5FBozQVU47sW3lqBdykYQK1c0l4qMjOAvYzCEaSStmolCOmDulzNBsB6OSkWJRU45FdpgkIO4mWNGzDu1fUqGjIrTDLlmSbD6yJAz9Dk-JfSkY_Zlp4_3tjJxMSHNsQd4hGmpkFvgqqYOwo2W8VnkyNWqoaNowbD5EPyqunwDx0atAQ)