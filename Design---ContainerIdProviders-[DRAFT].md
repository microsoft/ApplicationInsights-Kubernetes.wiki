## Overview

Container id is useful. In telemetry, it helps locate exactly which instance, at when, events got emit. In this library, it is also used to locate the pod.

_This design at this stage is specific to code running on **Linux**, we don't support getting container id on **Windows** yet._

### Cascading container id providers and why

We have multiple container id providers, trying to get different container ids from various locations. That is needed because there are various ways to get container id depending on the configurations, for example, is the host using `cgroupv1` or `cgroupv2`, is the runtime `docker engine` or `containerd`. 

Unfortunately, at this moment, there's no fully consistent way to get container id with in a docker container.

### Current fallbacks

Here's how the fallback happens today:

[![](https://mermaid.ink/img/pako:eNptkctOwzAQRX_FGrFMBSzJAonm1SDEokVIyGFhxdPGam1HxoZCkn_HuCWkFbOy5p57FuMOas0RYtgY1jbkYVkp4ueOXmTqPU60skwoNCV_JbPZLZl3jbDDgZmHTf_Sk4Qu0TqjyMgTXzihHnuS0qQw2rXP18coDVE2UWZ_ypOFb-d0lKfk45JI7ZQVaq2PsjyQxURWnMuKUbagqa63aDK18cL_dIvAlhNdea4rR909zZnY-SZEINFIJri_aPeDVWAblFhB7J-cmW0F0WEv2f4J93YlvkJ6cxWmUoOXuJYzixkXVhuI12z3hhEwZ_XqU9UQW-PwF0oF818nj9TwDZ1UjVg)](https://mermaid.live/edit#pako:eNptkctOwzAQRX_FGrFMBSzJAonm1SDEokVIyGFhxdPGam1HxoZCkn_HuCWkFbOy5p57FuMOas0RYtgY1jbkYVkp4ueOXmTqPU60skwoNCV_JbPZLZl3jbDDgZmHTf_Sk4Qu0TqjyMgTXzihHnuS0qQw2rXP18coDVE2UWZ_ypOFb-d0lKfk45JI7ZQVaq2PsjyQxURWnMuKUbagqa63aDK18cL_dIvAlhNdea4rR909zZnY-SZEINFIJri_aPeDVWAblFhB7J-cmW0F0WEv2f4J93YlvkJ6cxWmUoOXuJYzixkXVhuI12z3hhEwZ_XqU9UQW-PwF0oF818nj9TwDZ1UjVg)

* When environment variable of `ContainerId` is provided, it is the most straightforward way to get the container id. However, this requires the variable to be setup, where there's no consistent way to do that.
* Using info from `cgroupV1` has been working until `cgroupV2` becomes popular. And the container id is not easy to fetch any further.
* `MountInfo` is a practical substitution to get container ids, the mount point vars by different container runtime, thus `containerd with mountinfo` or `dockerengine with mountinfo`.

  With all those fallbacks, a compromise is that they all rely on implementations rather than abstractions.

* What happens when all of the info are failed

    * Warning info will be output to the log to remind the user, 