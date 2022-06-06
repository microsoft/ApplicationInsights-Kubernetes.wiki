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

  With all those fallbacks, a **compromise** is that they all rely on implementations rather than abstractions. And implementations could change. It actually happened once for `cgroup v1` during the early ages. It is still expecting to happen until we have an abstraction to describe how to get container id with in a container.

* What happens when all of the info are failed? Today, it will output a warning, and since there's no container id, logic to locate pod will not work, leading to no *enhance* of the telemetry.

* That could be mitigated by setting up the container id in the environment variable of `ContainerId`.

### Implementing a container id provider

[![](https://mermaid.ink/img/pako:eNqlVE1rwkAQ_SthT_1QaI8N4qFqxYNFUDwFypiMcTHZlclEtNb_3nVTaSKrSemewr43781HZg8i1BEKX4QJZFlfQkyQBsozZ9TTikEqpFE0Ib2VEZLX-Wq3vYHaStIqRcVzIAmLBB3cOpU3meArZBhdjb3F8B6MRFl8DByuGkVa996QdL65an0Vtr4FOn-ueDqSKVtdsOsz7OtwjTRQsQHHOlc8UkvdqM8Vd6dMJZWmRrb0erkGvT8D_X_U5RCppNHMpBhnjZTdDeeffCgIp9PpSMVISwix2_29flxonXgz2g-Rx_tCApWRuLsvSMeyR7PNKrm2MyapYhuoqRL4Dik6LG6Np1IOLIw2hFyu5mz3wUAx8knLYeGY2R8aNQHKylU7G1WzvmXSxeIVUPPlEi2RIqUgI_NK2jICwSs0vRW--YyA1oFoFfcp7Ga446n8tOjLkz2BOhqRfBMB4yCSrEn4S0gybAnIWU_3KhQ-U45n0s8z_MM6fgOfNPdJ)](https://mermaid.live/edit#pako:eNqlVE1rwkAQ_SthT_1QaI8N4qFqxYNFUDwFypiMcTHZlclEtNb_3nVTaSKrSemewr43781HZg8i1BEKX4QJZFlfQkyQBsozZ9TTikEqpFE0Ib2VEZLX-Wq3vYHaStIqRcVzIAmLBB3cOpU3meArZBhdjb3F8B6MRFl8DByuGkVa996QdL65an0Vtr4FOn-ueDqSKVtdsOsz7OtwjTRQsQHHOlc8UkvdqM8Vd6dMJZWmRrb0erkGvT8D_X_U5RCppNHMpBhnjZTdDeeffCgIp9PpSMVISwix2_29flxonXgz2g-Rx_tCApWRuLsvSMeyR7PNKrm2MyapYhuoqRL4Dik6LG6Np1IOLIw2hFyu5mz3wUAx8knLYeGY2R8aNQHKylU7G1WzvmXSxeIVUPPlEi2RIqUgI_NK2jICwSs0vRW--YyA1oFoFfcp7Ga446n8tOjLkz2BOhqRfBMB4yCSrEn4S0gybAnIWU_3KhQ-U45n0s8z_MM6fgOfNPdJ)

* Every class that implements IContainerIdProvider owns a way to provide the container id;
* File-based container id is an abstraction of the providers that get the info from a file, and composes a parser (matcher) to extract the container id from the content of the file.

### Contribution guideline

It is appreciated you considering contribute to `IContainerIdProvider`. Pick the right extension point saves you time and keeps the code consistent, and it boils down where the container id is fetched and how is it fetched.

* If it comes from a file (like `/proc/self/cgroup` or `/proc/self/mountinfo`), inherit `FileBasedContainerIdProvider`; For testability, when possible, use the provider class as the composer of `IContainerIdMatcher`, and put the logic to identify container id in the matcher - so that the matcher could be easily tested.

* If it comes from somewhere else, an environemnt variable for example, implement `IContainerIdProvider`. It is recommended to having it compose a mather/parser unless it is very straightforward.