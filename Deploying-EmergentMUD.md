## Secrets
I recommend registering both a production and a test app in Facebook and Google. Things like allowed redirect URIs and analytics can get difficult if you don't keep dev separate from production.

Facebook has built in functionality for creating a "test" version of your application in their console, while for Google you just need to generate two sets of credentials for your application. Put one `secrets.env` on your production box and the other in your dev environment, and you're all set.

## Data Store
The Docker container for the [PostgreSQL](https://www.postgresql.org/) data store is sufficient for development but is **not configured for security or performance** at all. It is just the default container off the web. For my own production deployment I am using an Amazon RDS PostgreSQL instance, which is tuned for performance by Amazon.

If you plan to run EmergentMUD for real, it would be a good idea to carefully configure your [PostgreSQL](https://www.postgresql.org/) instance according to the best practices spelled out in its documentation. You should also consider running it as a cluster so it is highly available. How to do all of this is well out of scope for this document, but there are lots of resources on the internet that will tell you how to do it if you are curious.

## Deployment Architecture

My production deployment of EmergentMUD consists of an EmergentMUD Docker container in an [Amazon ECS](https://aws.amazon.com/ecs) cluster and a [PostgreSQL](https://www.postgresql.org/) RDS instance. The secrets are provided to the game as environment variables (no `secrets.env` file).

For your own deployment you could certainly run a PostgreSQL Docker container or a stand-alone instance of PostgreSQL, but you would need to tune it for performance yourself.

My ECS cluster is behind an [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) that provides SSL capability through the [AWS Certificate Manager](https://aws.amazon.com/certificate-manager/), which provides free SSL certificates and automatically renews them. Couldn't be easier, and all the traffic is encrypted.

Please note that OAuth is *not secure* unless you also use HTTPS connections. Without a secure connection you will leak secrets every time a player connects to your game and somebody could steal your players' information.