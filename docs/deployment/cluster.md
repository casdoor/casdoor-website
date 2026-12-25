---
title: High-availability cluster
description: Run several Casdoor nodes behind a load balancer, with one leader for the scheduled jobs, tickets and caches shared between the nodes, and draining for rolling upgrades.
keywords: [high availability, cluster, load balancer, rolling upgrade, redis, leader election]
authors: [hsluoyz]
---

Casdoor can run on several nodes behind a load balancer, so that one node failing or being upgraded doesn't stop sign-ins. There are two levels:

- **Several nodes, every edition**: point the nodes at the same database and the same Redis (`redisEndpoint`). Sign-in sessions, device authorization requests and the IDs of used SAML assertions are then shared, and a user stays signed in whichever node a request reaches.
- **Cluster mode, Enterprise edition**: turn on `clusterMode` as well. The nodes then elect a leader that runs the scheduled jobs, share the short-lived tickets and codes that would otherwise stay on one node, tell each other when a cached setting changes, and can be drained one by one for a rolling upgrade.

## What cluster mode adds

| Without cluster mode | With cluster mode |
|---|---|
| Every node runs the scheduled jobs, so a webhook can be delivered once per node and a syncer runs on every node | Only the leader runs them: webhook delivery, syncers, token and record cleanup, permission expiry, subscription roles, security policy jobs, password rotation of privileged accounts, access reviews and provisioning |
| CAS tickets, pushed authorization requests, device trust challenges, ID-JAG replay checks and the counts of wrong verification codes stay in the memory of the node that created them, so the next request has to reach the same node | They are kept in Redis and work on any node, no sticky sessions needed |
| A change to the global settings, a flow or a security policy reaches the other nodes when their cache expires, up to a minute later | The node that saved the change tells the others through Redis, and they drop the cached copy at once. This covers global settings, flows, device trust, syncer schedules, LDAP auto sync, webhooks, security and enterprise policies, and provisioning |
| No view of the nodes | The **Cluster** page lists the nodes and lets you drain one before you upgrade it |

## Set it up

1. Run every node against the same database and the same Redis. Redis Cluster works too, see `redisEndpoint` in the [configuration reference](/docs/basic/configuration).
1. Add the enterprise license to every node, see [self-hosted pricing](https://www.casdoor.com/pricing/self-hosted).
1. Add these lines to `conf/app.conf` of every node and restart it:

   ```ini
   redisEndpoint = 10.0.0.5:6379,100,<redis-password>
   clusterMode = true
   clusterNodeName = node-1
   clusterDrainSeconds = 10
   ```

   `clusterNodeName` is the name shown on the **Cluster** page, `<host name>:<httpport>` by default. `clusterDrainSeconds` is how long a node keeps answering requests after it receives SIGTERM, 10 by default.

1. Point the health check of the load balancer at `GET /api/health`. It answers 200 when the node serves requests, and 503 when the node is being drained or can't reach the database.

When several nodes start at the same time for the first time, they create the tables and the built-in data one after another, so that they don't fail on each other's indexes.

Without an enterprise license, a node with `clusterMode = true` keeps working on its own, as it would without the option, and the **Cluster** page says that the feature needs the Enterprise edition.

## The leader

The nodes elect the leader through a Redis key that expires after 15 seconds and that the leader renews every 3 seconds. A node stops running the scheduled jobs a few seconds before its key could expire, so two nodes never run them at the same time. When the leader stops, another node takes over within about 15 seconds. A node that is being drained gives up the leadership.

## The Cluster page

Global administrators find the page at **Admin** > **Cluster** (`/cluster`). It shows:

- The number of nodes, how many of them serve requests, the leader and the Redis address.
- For each node: its name, host and process ID, whether it is the leader, serving or draining, its version, when it started, its last heartbeat and its memory.
- A warning when the nodes run different versions, which is expected in the middle of a rolling upgrade.

The same data is available as `GET /api/get-cluster-status`.

## Rolling upgrades

Upgrade the nodes one at a time:

1. On the **Cluster** page, click **Drain** on the node, or call `POST /api/set-cluster-node-draining?id=<node-id>&draining=true`. Its `/api/health` answers 503 within a few seconds and the load balancer stops sending it new requests. The last node that serves requests can't be drained.
1. Upgrade and restart the node. It joins again as a new node and serves requests at once. Click **Resume** instead if you drained it without restarting it.
1. Go on with the next node.

You can also stop a node directly: on SIGTERM, as sent by `docker stop` or Kubernetes, a node starts draining, keeps answering for `clusterDrainSeconds` seconds while the load balancer notices the failed health check, and then exits. Set `terminationGracePeriodSeconds` of the pod longer than `clusterDrainSeconds`.
