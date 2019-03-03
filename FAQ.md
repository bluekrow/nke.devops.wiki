#### Maintainer Intruction is deprecated, which is the alternative?
Use the LABEL instruction  
`LABEL maintainer="someone@some.domain.com"`
#### In a DockerFile, what is the difference between using an OS fixed version (with update & upgrade), and using the latest version
- If we use the latest version and update and upgrade it, the probability of breaking compatibility is small, which means our DockerFile will continue to work.
- If we use the _latest_ version, when a new distribution version is released, there is a great chance for our DockerFile to stop working. 
#### Why should the logs always must be outputted __outside__ the container?
Because we want our container to be the same size. This way the logs can be captured from the outside, without having our container full of logs and growing in size to the infinite.
#### When should we be using Compose and when Swarm?
We can use Compose when creating Docker container locally (e.g. Proof of concepts), and then we can use Swarm to deploy containers on clusters.
#### How can a container act as a Worker?
Once the _master_ container is online, we can add another, just as we added the first one, but specifying that it should be joined as worker.