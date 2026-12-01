---
layout: post
title: "Build RPM packages"
date: 2021-07-17 14:25:00 +0200
last_modified_at: 2026-12-01
categories: rpm build
description: >-
  Why outdated distribution packages push you to build your own RPMs, why a
  shared build host breaks them, and how Docker and Docker Compose fix it.
---

> **Update, December 2026.** CentOS Linux 8 reached end of life on
> 2021-12-31 and CentOS Linux 7 on 2024-06-30
> ([CentOS announcement](https://www.centos.org/centos-linux-eol/)). The
> question below of where to move has been answered by Rocky Linux,
> AlmaLinux and CentOS Stream. The build approach itself has not changed.

For a long time I have used CentOS to run web applications and hosting
services.

CentOS 7 is a long-term release, supported until mid-2024. That is enough time
to decide where to go next: upgrade to CentOS Stream, or move to another
distribution such as [openSUSE Leap](https://get.opensuse.org/leap/) or one of
the CentOS 8 rebuilds ([AlmaLinux](https://almalinux.org),
[Rocky Linux](https://rockylinux.org), [Oracle Linux](https://www.oracle.com/linux/)).
By 2023–2024 it should be clear whether those rebuilds are successful, well
supported and backed by a strong community.

I see no problem in using CentOS Stream. Its model shifts more attention to
patch management inside the organisation, but in general it is a very positive
move: newer software out of the box removes much of the need to build custom
packages and to maintain custom corporate repositories and OS builds.

## Why build packages at all

Outdated stock packages are always a problem. In CentOS 7 the default PHP is
5.4.16, and it is hard to find a PHP application that still supports it. The
same holds for rsyslog, systemd, the kernel and more. For PHP there is a great
solution, [Remi's RPM repository](https://rpms.remirepo.net); for the kernel or
systemd newer versions are much harder to find.

So the best way is to upgrade the OS. Otherwise the only options are upstream
packages, which work well for [rsyslog](https://www.rsyslog.com/rhelcentos-rpms/),
[nginx](https://nginx.org/en/linux_packages.html#RHEL) and
[OpenResty](https://openresty.org/en/linux-packages.html#centos), or building
your own packages with
[rpmbuild](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/packaging_and_distributing_software/index).
Shipping your own software is another reason to build RPMs.

## The trouble with a shared build host

The problem with rpmbuild has always been isolating the build environment on
the build server.

It is usually a bad idea, for example, to build `httpd` on a server where `php`
has just been built without cleaning up first. A PHP build pulls in many
dependencies to provide every useful (and just-in-case) extension. Apache needs
PHP at most, not its whole set of dependencies, and is minimalistic on its own.
But both projects use [autotools](https://www.gnu.org/software/automake/manual/html_node/Autotools-Introduction.html)
configure scripts, which detect as many features of the build environment as
they can and build them in. Apache then ends up with unexpected modules found
by `configure`, and the RPM requires unexpected dependencies. That does not
matter when PHP and Apache run on the same host from the same repositories, but
a separate Apache installation can hit dependency problems, especially when
PHP was built against a different set of repositories.

A separate build environment per package was also tedious, especially while
developing patches or testing a new build configuration. The Fedora project
has a framework for this, [Koji](https://fedoraproject.org/wiki/Koji), which
uses [Mock](https://github.com/rpm-software-management/mock/wiki) to build in a
chroot. It suits building many packages for many architectures, less so a few
packages on top of a standard distribution.

## Docker and Docker Compose

Docker and Docker Compose solved all of this. Each build runs in a clean,
minimal environment that is easy to reproduce anywhere: a Linux PC, a Mac
laptop, a Windows workstation. Nothing left over from a previous build can
affect the current one. With Docker Compose one workflow builds several
configurations for several distributions in parallel.

The same containers run in CI: CircleCI, Travis CI, GitHub Actions, Jenkins and
GitLab CI build the packages and publish them to repositories. Later the same
pipeline also produced Docker images with the software preinstalled, for
developing and running web applications.
