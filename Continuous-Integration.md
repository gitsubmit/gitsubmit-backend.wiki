We'll use Jenkins CI for automated testing and continuous integration. There are plenty of of plugins across the various other tools we'll use that make Jenkins integration and usage pretty slick.

# Server Info

The server is located at gitsubmit.com. [Jenkins is served from port 5123 of the api subdomain: api.gitsubmit.com:5123.](http://api.gitsubmit.com:5123)

Authentication into Jenkins is based on users on the linux server. First thing to do to get access is have an account made on the server.

Authenticated users are allowed to manage any part of Jenkins. Please be careful when making changes to system configurations!

# Jenkins plugins

## [GitHub integration](https://wiki.jenkins-ci.org/display/JENKINS/GitHub+Plugin)

The GitHub plugin makes it so that when commits are made to our GitHub repository, Jenkins can immediately trigger a "build" (or in our case, tests).

## [Slack integration](https://wiki.jenkins-ci.org/display/JENKINS/Slack+Plugin)

The Slack plugin let's Jenkins notify us on slack when a build finishes. (We can turn off "success" notifications if they become annoying, but this will help us immediately identify bugs).