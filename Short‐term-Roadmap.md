_This page will be constantly updated. Please open a [Github issue](https://github.com/kurtosis-tech/kurtosis/issues/new?assignees=leeederek%2Cthylocine33&labels=docs&projects=&template=docs-issue.yml) if you notice any issues here & let us know in our [Github Discussions](https://github.com/kurtosis-tech/kurtosis/discussions/categories/q-a) page if you have feedback or questions about anything here! Last updates: Aug 1, 2023_

# Roadmap
To enable more use cases and ensure that the Kurtosis-defined and built environments are delivering continuous value to our users, we’re elated to share that we’re now going to build in support of persistent or long-lived environments. Doing so hardens the value proposition that we offer for both dev and test, and opens a new world when it comes to production use cases. Tactically, these efforts are in support of our goal to extend Kurtosis across the entire development lifecycle.

Based on the feedback from our users, we’re investing a ton into supporting use cases that involve a persistent environment in the cloud. Our investments will be spread across various features and improvements but will generally fall into one of the below buckets:

- More robust support for various workflows involving enclaves deployed on Kubernetes. This includes support for graceful blue/green rollouts, support for replication controllers like ReplicaSet (RS), and cleaner ways to interact with the cluster from the outside.
- Idempotent runs that enable a developer to make changes to the Starlark package & Kurtosis will apply those changes to a long-lived enclave deterministically.
- Frontend improvements to support a cleaner interface for users to deploy & interact with a long-lived enclave in the cloud. These improvements would be in service of ensuring that the experience is as seamless and self-service as possible.
- Connectivity to and from long-lived enclaves to standardize, both from a user experience and technically, how one would get traffic to and from the enclave. This scope of work will include making it seamless to set up and manage the connection as well.
- Persisting data across enclaves, services within those enclaves, and beyond the lifecycle of a service and enclave as well. This includes the supporting workflows for trivial manipulation of the data inside a container.
- Centralized logging infrastructure to aggregate logs from everything inside an enclave, making them easily queryable, and storing them somewhere so that they can be used beyond the life of the enclave.
- Fully managed Kloud infrastructure and self-service workflows for a stress-free, easy way to deploy test and dev environments to remote infrastructure. 
