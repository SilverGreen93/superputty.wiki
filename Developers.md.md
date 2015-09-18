# Guide for Developers

## Introduction
These are some guidelines that developers should be using when working on the SuperPuTTY application as developers

## Patches

If you have made changes to the SuperPuTTY Application or fixed a bug please send a pull request with your changes. If you prefer you can submit a patch as a unified diff in the issue tracker. Patches should be made against the trunk (Master) branch in most cases.

## Commit access

We are happy to provide commit access to anyone who shows a willingness to further the development of SuperPuTTY and shows a history of submitting useful patches to the project.

## Source Tree Layout

**master** is where current development happens and can be unstable or unusable but should always compile.

**branches** is where experimental features are developed. Any developer with commit access should use a naming scheme to make clear what the branch is and who the developer is e.g. jradford-lua might indicate developer jradford is experimenting with integrating lua into the application.

**tags** is where stable releases are located.

## Version Numbering

We will do our best to follow the Semantic Versioning guidelines as outlined on this website http://semver.org/ for version numbering. API changes are also meant to convey backwards compatibility with configuration files. 