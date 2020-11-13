Write a plan about the technical server design for the service...

* psql on a separate host
* Let's figure out if we can collaboratively use the bridge services running on Kapsi's instance?
* Make synapse run on multiple hosts from the get-go?

We could take the setup Kapsi is running as a base, and make adjustments to ensure future scalability without major pain points... Eg, dedicate hosts for just synapse.

## Resource planning?

* What is our best estimate of resource use?
* Make a specification of the VMs needed. Amounts & spec...

## Other dependencies

- [ ] Check if we can use Kapsi's SMTP for sending outbound password recovery emails