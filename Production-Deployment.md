## Considerations for Production Deployments
### Secrets
I recommend registering both a production and a test app in Facebook and Google. Things like allowed redirect URIs and analytics can get difficult if you don't keep dev separate from production.

Facebook has built in functionality for creating a "test" version of your application in their console, while for Google you just need to generate two sets of credentials for your application. Put one `secrets.env` on your production box and the other in your dev environment, and you're all set.

In Google you can simply create two sets of credentials for the same application.

### Data Store
The Docker container for the [MongoDB](https://www.mongodb.com) data store is sufficient for development but is **not configured for security or performance** at all. It is just the default container off the web. On my machine it [complains about Transparent Huge Pages being enabled](https://www.digitalocean.com/company/blog/transparent-huge-pages-and-alternative-memory-allocators/) and will most likely gobble up large amounts of memory and eventually crash if you just leave them running long term. So far though, that's exactly what I've been doing and it has worked out well enough. I expect that will change when there is a regular player base.

If you plan to run EmergentMUD for real, it would be a good idea to carefully configure your [MongoDB](https://www.mongodb.com) instance according to the best practices spelled out in its documentation. You should also consider running it as a cluster so it is highly available. How to do all of this is well out of scope for this document, but there are lots of resources on the internet that will tell you how to do it if you are curious.

### Deployment Architecture

The production deployment of EmergentMUD consists of an EmergentMUD and a [MongoDB](https://www.mongodb.com) container in an [Amazon ECS](https://aws.amazon.com/ecs) cluster. The secrets are provided to the game as environment variables (no `secrets.env` file). The database is not tuned for performance or stability, but so far tuning has been unnecessary. I fully expect to have to do that when the game starts to see more use.

The ECS cluster is behind an [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) that provides SSL capability. Please note that OAuth is *not secure* unless you also use HTTPS connections. Without a secure connection you will leak secrets every time a player connects to your game and somebody could steal your players' information.