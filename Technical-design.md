Write a plan about the technical server design for the service...

Decisions:

* psql on a separate host
* We can collaboratively use the bridge services running on Kapsi's instance.
* Make synapse run on as a worker enabled setup on a single VM at this point. Split out when needed, as it is as hard to do now as it'd be later.
* Use the same ansible roles used for kapsi.fi, and make adjustments if needed. Eg, dedicated hosts for synapse and postgres. The roles are available [here](https://gitlab.com/uumas/matrix-ansible-public). The repo could be moved to github under matrix-ax. 
  * Another option would be [matrix-docker-ansible-deploy](https://github.com/spantaleev/matrix-docker-ansible-deploy) which is more widely used but doesn't support workers yet. There's a pr with worker support but it doesn't implement generic worker load balancing as described in the synapse worker docs so it doesn't scale.

Open questions:

* Could we also use [matrix-media-repo](https://github.com/turt2live/matrix-media-repo) for shared media storage with kapsi.fi?
* Check if we can use Kapsi's SMTP for sending outbound password recovery emails?
  * Maintaining a SMTP server is PITA. Avoid, if humanly possible.

## Resource plan

Our best estimate of resource use for intermediate time scale is similar to matrix.kapsi.fi.

### Synapse-VM

16 cores, 32 GB RAM, 100 GB disk space

Services:

* Synapse with workers
* nginx as a frontend proxy
* Redis

### Postgres-VM

8 cores, 8 GB RAM, 100 GB disk space

Services:

* PostgreSQL


## Registration/login

* [token based registration](https://github.com/ZerataX/matrix-registration)?
  * Single-use tokens could be made available to existing users
  * Also give single-use tokens to anyone who asks?
    * Use [middleman bot](https://github.com/elokapina/middleman) for support account which could be monitored by admins
    * email for users not using matrix yet
    * an account request form on the website?
  * Multi-use tokens could be created for events or similar.

## Other dependencies

