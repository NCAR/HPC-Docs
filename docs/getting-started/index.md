# Getting started with NSF NCAR HPC resources

## Eligibility

* To use Derecho, you must be a U.S.-based researcher.
* Your research must be in the Earth system sciences or related to Earth system science.
* Most projects require an NSF award, but we do offer access to graduate students, postdocs, new faculty, and for classroom use or data analysis without NSF funding.

There are no other requirements.


## Requesting an allocation

1. Check [what we offer](https://www.cisl.ucar.edu/computing-data) to confirm that Derecho meets your project’s needs.
1. Visit the [allocations](https://arc.ucar.edu/xras_submit/opportunities) page on the [ARC Portal](https://arc.ucar.edu/).
1. Sign in, or create a new profile.
1. Click [Opportunities](https://arc.ucar.edu/xras_submit/opportunities).
1. Select a project type. The [project type descriptions](../allocations/index.md) explain each one.
1. Fill out a brief request form with information about your project.
1. Our team reviews your request. Most requests are approved within a day or two.
1. Track your request’s status on the [“My Allocations”](https://arc.ucar.edu/xras_submit/opportunities) tab.


## Getting help

Search this documentation or contact the [Help Desk](https://ithelp.ucar.edu/plugins/servlet/desk/site/rc), where
consultants will work with you directly to solve your problem. [HPC Consulting Services](../user-support/index.md) describes all of our support options, including in-person and video consultations.


## Using this documentation

Once you are authorized to use NSF NCAR compute and storage resources, and you have [an account](./accounts/index.md) and the [necessary software](../environment-and-software/index.md), you can follow the procedures described below to log in.

These documentation pages, which can be navigated using the table of contents or the search bar, provide information on compiling your code, submitting jobs, and performing other common tasks on all NSF NCAR computing resources. Frequently used pages:

* [Managing Your Resource Allocation](../allocations/index.md)
* Compiling Code on [Derecho](../compute-systems/derecho/compiling-code-on-derecho/index.md) or [Casper](../compute-systems/casper/compiling-code-on-casper/index.md)
* Understanding and Customizing your [User and Software Environment](../environment-and-software/index.md )
* [Starting and Managing Jobs with PBS](../pbs/index.md)

!!!danger "Don’t run `sudo` on NSF NCAR systems!"
    If you need help with tasks that you think require `sudo` privileges, or if you aren’t sure, please contact HPC User Support before trying to run `sudo` yourself. The command fails when unauthorized users run it and sends a security alert to system administrators.


## Logging in

To log in, start your terminal or Secure Shell client and run an `ssh` command as shown here:


=== "Derecho"
    ``` shell
	ssh -X username@derecho.hpc.ucar.edu
	```
=== "Casper"
	``` shell
	ssh -X username@casper.hpc.ucar.edu
	```

After running the `ssh` command, you will be asked to authenticate to finish logging in.

The `-X` is optional and requests simple `X11` graphics forwarding to your client.  You can omit `username` in the command above if your Casper username is the same as your  username on your local computer.

!!! tip
    Some users (particularly on Macs) need to use `-Y` instead of `-X` when calling `ssh` to enable X11 forwarding.

## New user resources

* [New User Training Tutorial](./tutorials-and-calendar/new-user-training.md): includes archived slides and interactive notebook exercises.
* [Video - New User Training for HPC Systems](https://www.youtube.com/watch?v=CK5Hcl2eEj4)
* [Getting Started on Derecho](../compute-systems/derecho/index.md)
* [Getting Started on Casper](../compute-systems/casper/index.md)

<iframe src="https://docs.google.com/presentation/d/1n6uu1dWlYWXS21ia4Qlreuzar-9XYgHldlT2lBlLSns/embed?start=false&loop=false&delayms=3000" frameborder="0" width="1280" height="836" allowfullscreen="true" mozallowfullscreen="true" webkitallowfullscreen="true"></iframe>
