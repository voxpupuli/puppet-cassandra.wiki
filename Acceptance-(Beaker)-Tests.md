# Overview
After release 1.6.0 something had to be done with how long the acceptance tests were taking.  This was for two reasons:

1. The tests took far too long (see the table below).
2. The tests were running on my crappy laptop.  This basically bricked the poor thing while the tests ran.

Times for running beaker tests with the vagrant hypervisor:

OS Image|Time to Load|Total Time|
-------------|-----------------:|-------------:|
centos-66-x64|3:29|8:38|
centos-7-x64|3:19|7:46|
debian-78-x64|3:04|5:30|
ubuntu-server-1204-x64|2:30|4:57|
ubuntu-server-1404-x64|3:06|7:04|
**TOTAL**|**15:28**|**33:15**|

I also wanted a solution other than simply upgrading my laptop.  This was because it was a rather lazy solution, I am rather tight with money and most importantly I wanted to increase the transparency testing and previously the acceptance tests were not available to be seen.

# Solutions

![](https://cloud.githubusercontent.com/assets/12378663/14579789/0ef97362-03af-11e6-9c27-26cb01f3e6fa.png)


## Docker Containers Instead of Vagrant Nodes
Firstly, I looked at changing the hypervisor for the beaker nodes from Vagrant to Docker [1].  This is all carried out in the node files configured for beaker [2].  In brief, for CentOS 7, this involved changing the file from:

```YAML
HOSTS:
  centos-7-x64:
    roles:
      - master
    platform: el-7-x86_64
    box : puppetlabs/centos-7.0-64-nocm
    hypervisor : vagrant
CONFIG:
  type: foss
  vagrant_memsize: 2048
```

To this file suitable for Docker:

```YAML
HOSTS:
  centos-7-x64:
    roles:
      - master
    platform: el-7-x86_64
    image: centos:7
    hypervisor: docker
    docker_cmd: '["/sbin/init"]'
    docker_image_commands:
      - 'yum -y install gcc tar'
CONFIG:
  type: foss
  log_level: info
```

The effect this had on timings (still using my crap laptop) was as follows:

Docker File|Time to Load|Total Time|
-------------|-----------------:|-------------:|
centos-66-x64|0:26|3:54|
centos-7-x64|0:50|4:27|
debian-78-x64|1:55|2:51|
ubuntu-server-1204-x64|2:05|3:37|
ubuntu-server-1404-x64|1:10|4:41|
**TOTAL**|**6:26**|**19:30**|

This equates to a 41% improvement in performance.  Another advantage of Docker over Vagrant is if the node that the beaker tests are running on is a virtual node.  Having a hypervisor running on top of another hypervisor has a pretty bad effect on performance.

One problem encountered was that the Docker image for CentOS 6 does not behave well with iptables.  Therefore the firewall tests for the platform don't work.  It works fine for CentOS 7, Debian 7, Ubuntu 12.04 and 14.04.  Therefore the beaker manifest was altered to skip including the firewall class on the CentOS 6 platform.

## Spawning an AWS Node from Travis
To also show the results of acceptances tests on Travis to increase the transparency of the project, the tests are now using the Fog AWS API [3] to spawn a virtual node and then run the docker tests on it.  All of this was done with security provided with Travis encryption [4].  One side effect of this was that the running of Travis tests on GitHub pull requests has had to be disabled to avoid the overriding of the criteria of when the AWS node should be spun up as this costs me money.

## Conclusions
Basically the transition could be summarised as:

* A functional compromise had to be made concerning the firewall.
* A further compromise had to be made concerning the running of Travis against pull requests in the interest of security.
* The benefits of the increases in performance on the release pipeline and the transparency of the process seem to outweigh these detriments.

# References
[1] - *Beaker: Docker Support*, available at https://github.com/puppetlabs/beaker/wiki/Docker-Support.

[2] - *Beaker: How to Write a Beaker Test for a Module*, available at https://github.com/puppetlabs/beaker/wiki/How-to-Write-a-Beaker-Test-for-a-Module.

[3] - *Module for the 'fog' gem to support Amazon Web Services http://aws.amazon.com/*, available at https://github.com/fog/fog-aws

[4] - *Travis CI: Encrypting Files*, available at http://docs.travis-ci.com/user/encrypting-files