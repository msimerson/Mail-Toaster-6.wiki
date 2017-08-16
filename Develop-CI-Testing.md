The Travis-CI testing available is limited to running in Docker containers on Linux based hosts. That precludes doing any serious testing with it. The following is a workaround that permits testing on bare metal (painful) or VMs (awesome, if they have snapshot support) via GitLab's gitlab-runner using the SSH executor.

## Synopsis

1. Fork the GitHub repo to your GitHub account
2. Import your GitHub clone to your GitLab account
3. Install [gitlab-runner]() on a host with network access to the test VM
4. 



There is a roundabout