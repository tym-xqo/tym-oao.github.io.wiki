# Monitoring Postgres and ETL on GKE with Stackdriver

## Overview

Basic Stackdriver monitoring comes pretty much out of the box with Google Cloud Platform. I had to enable the monitoring API for our project, which is easy enough to do [in the console](https://console.cloud.google.com/apis/api/cloudmonitoring/overview?project=lexical-cider-93918). For GKE metrics, monitoring also has to be enabled for each Kubernetes cluster, but this is the default behavior on cluster creation. Google Cloud Monitoring is free for now, while in beta. Eventual pricing when it reaches full release is not available.

Besides to GCP resources, we could also use GCM to monitor AWS installations, should we ever want to place anything there. Support for other cloud providers is not available.

For Postgres monitoring and certain other metrics, it is necessary to install the monitoring agent. For purposes of this investigation, I used `kubernetes run` to deploy a generic Debian container, and installed interactively in a shell. For production use, we'll want a Dockerfile

- [Cloud monitoring documentation](https://cloud.google.com/monitoring/docs/)
- [Monitored resources](https://cloud.google.com/monitoring/api/resources)
- [Available metrics](https://cloud.google.com/monitoring/api/metrics)

## Advantages/Successes

- Basic usage is straightforward and, as noted, automatic
- Setup for PostgreSQL requires monitor agent, but that's easy as well
- Agent plugin for Postgres returns decent set of metrics
- out of the box, and we can also add arbitrary custom queries for anything else
- Wide variety of integrated notification mechanisms, including Slack

## Difficulties/Issues/Drawbacks

- Unclear how to tie alerts to log events (I think this is possible, but needs more investigation)
- Uptime checks are based on network access, not great for resources that don't expose services
- GKE metric policies are tied to containers within pods. While this is sensible (we shouldn't care if a pod goes down as long as its RC can bring up a new one quickly enough), it doesn't seem to allow for alerting in case an RC goes down (the container resource simply stops being monitored).

## Set up during prototyping

These are all working now:

- Uptime checks (TCP connection on port 5433) for warehouse and data mart Postgres instances every 1 minute
- Alerting policies for CPU metric absent > 5 minutes for warehouse, data mart, and api-postgres
- monitoring agent installed and collecting stock metrics for warehouse and mart <https://app.google.stackdriver.com/services/postgresql>
- Stock container engine monitoring set up <https://app.google.stackdriver.com/gke>

## Next steps

- Create standard container for monitor agent, and add to all Postgres pods
    - Include interesting custom queries in `postgresql.conf`
- Further research into log metrics and alerting
    - Would like to set up alerts for Kubernetes objects going down or coming up (nodes, pods, etc)
    - App error alerting
    - Luigi log parsing/alerting
- ETL status reporting (_Note_: will want to use Tableau for this, rather than Stackdriver)
    - Fix luigi-central container so it has the right config for storing history in Postgres
