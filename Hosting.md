### Candidates:

Looking into free tiers only, no purpose paying money for something without too many performance requirements. 

## Firebase

TODO

## [Heroku](https://www.heroku.com/pricing)

### Code

**Pros:** PaaS service. Probably permanently free for our use case. We have 512MB RAM and 1 web and 1 worker dyno. The web dyno sleeps after 30 minutes of inactivity, this should be ok since we will probably have rare calls and we can tolerate some latency for the response. It's pretty simple to deploy new code, just pulls from git.

**Cons**: We might lose flexibility down the road. Heroku does not offer much more for no or little money.

### Data

Free tier offers Postgres up to 10k rows.

**Pros**: Free
Cons: 10k is not a lot and we're pretty tied to one solution.

## [AWS Lambda](https://aws.amazon.com/lambda/pricing/) + RDS

Code:
**Pros**: A lot of integration with AWS services. Free: 400,000 GB-s per month + 1M executions. Permanently free.

Cons: Still underdeveloped tools, vendor lock-in, can't use most of the usual web frameworks like Spring, Flask...

### Data

This and other AWS combinations use [RDS](https://aws.amazon.com/rds/). In free tier we have 20 GB of General Purpose Storage on db.t2.micro instance. **Free for 12 months**. 

## [Azure Functions](https://docs.microsoft.com/en-us/azure/azure-functions/functions-overview)

**Pros**: Pretty much similar pros to AWS Lambda, except cons. Same pricing, 400,000 GB-s per month + 1M executions

**Cons**: Alternative to SAM (Azure Functions Toolkit) is in preview for most technologies which are not .Net Core. Much more service integrations are provided on AWS. 

## AWS EC2 + RDS

EC2 is an IaaS offering, which means manual provisioning and deployment. Free for 12 months on t2.medium. Flexible. It's probably best to pair with AWS API Gateway. We could use the vm for other stuff, maybe staging and so on.

## Azure EC2 + SQL
Same as AWS EC2 EXCEPT that Azure AWS Api Management is not free YET!

Azure SQL is limited to 250GB of storage, for 12 months.

## AWS ECS + RDS

## Azure AKS + SQL

## Alibaba

为什么不 :-)