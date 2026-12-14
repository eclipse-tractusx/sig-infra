# Changelog

All notable changes to this sig-infra repository  will be documented in this file.

This is our Home of reusable workflows and actions and The System Team uses it also as a supporting repository for Support Requests and Issue Tracking.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## Added

- Added a `category` input to the reusable Trivy workflow, so one repository can upload several image scans (e.g. the latest release and the main branch) without their results replacing each other.

- Added script to search for specific files in all the `eclipse-tractusx` repositories. Providing which repositories have which file and which repository has no file from the list at all.

- Added script to create an issue in all the `eclipse-tractusx` repositories that were indicated in a list of repositories.

Currently, we have multiple reusable workflows in this repository. Please check out the [README.md](README.md) for further information.

Also see the [actions folder](.github/actions) with custom actions and workflows under [workfows](.github/workflows).
