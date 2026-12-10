# Minimum Viable Governance

## What is Minimum Viable Governance?

Minimum Viable Governance (MVG) - currently in beta - is a repository-based approach for putting lightweight governance into free and open source projects that are run in version control systems. It provides an overall two-tier organizational governance structure for a set of free and open source projects. At the top level (called an "organization" on GitHub), there is a technical steering committee to make decisions about the overall direction and coordination between all the organization's projects. Underneath that top level are the individual projects, with lightweight, consensus-based governance.

There are two folders. The first, org-docs, provides top-level organizational governance and policies for a technical steering committee (TSC). The second folder, project-docs, holds the governance documents for each individual project, subject to the policies and oversight of the larger organization.

Minimum Viable Governance is meant as a way to quickly stand up collaborations that can grow with your organization and projects. If your organization grows to the point where a corporate home becomes necessary, typically when your organization begins holding money, MVG is designed to make that transition easy.

## Why would we want to use this?

Minimum Viable Governance allows you to start an organization and sub-projects with simple governance in place at the outset - including legal terms, licensing and trademark issues, and due process. Having this governance in place early helps avoid disputes among participants down the road.

## How do we use this?

1. Review the documents and determine if this is right for you.
2. Describe the organization's mission in Section 1 of the [CHARTER.md](org-docs/CHARTER.md) file.
3. Put the org-docs in a repository for the organization's governance and have each initial TSC member "sign" the [STEERING-COMMITTEE.md](org-docs/STEERING-COMMITTEE.md) file by adding their name and organizational affiliation (if applicable) to the file.
4. For each project that will be under your organization's governance, follow the process in [Adding a project](#adding-a-project) below.
5. [Choose a license](https://choosealicense.com/) for each project. The RO-Crate Organization's default is the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
6. Get to work.

## Adding a project

The RO-Crate Organization and its Steering Committee are responsible not only for the RO-Crate specification but also for the projects the Organization governs. A new project can only be brought on board by a vote of the Steering Committee.

The governance documents for each project under the RO-Crate Organization are kept in this repository, in `project-docs/${project-name}/`. The copies in this repository are the authoritative versions; each project repository holds a copy.

### Setting up a new project

1. Create a directory `project-docs/${project-name}/` in this repository.
2. Copy the documents from an existing project (for example [project-docs/ro-crate-masp](project-docs/ro-crate-masp/)) into it and adapt them for the new project:
   - Replace the project name throughout.
   - Review the parts that are specific to the source project, such as the releases section of `GOVERNANCE.md` and the license link in `CONTRIBUTING.md`.
   - Make sure each document links to its authoritative version in this repository, e.g. `https://github.com/ResearchObject/governance/blob/main/project-docs/${project-name}/MAINTAINERS.md`.
   - List the initial maintainers in `MAINTAINERS.md`.
3. Commit the changes on a branch and open a pull request for the Steering Committee to approve.
4. Once the pull request is accepted, the project's maintainers copy the documents into the root of the project repository and push them, using whatever process the maintainers have agreed (pull requests, etc.).

### Changing a project's documents

Changes to a project's governance documents, including adding or removing maintainers, follow the same process:

1. Open a pull request against `project-docs/${project-name}/` in this repository.
2. The project's maintainers agree the change, following the project's own governance policy.
3. The Steering Committee approves and merges the pull request.
4. The maintainers copy the updated documents into the project repository.

Do not edit the copies in a project repository directly.

### Current projects

- [RO-Crate MASP](project-docs/ro-crate-masp/): project repository https://github.com/ResearchObject/ro-crate-masp (to be moved from https://github.com/Language-Research-Technology/ro-crate-masp)

## Contributing

Contributions to this project are [released](https://help.github.com/articles/github-terms-of-service/#6-contributions-under-repository-license) to the public under the [project's open source license](LICENSE).

Please note that this project is released with a [Contributor Code of Conduct](https://raw.githubusercontent.com/EthicalSource/contributor_covenant/release/content/version/2/0/code_of_conduct.md) (CoC). By participating in this project you agree to abide by its terms. Violations of the CoC should be reported to: opensource@github.com. To avoid confusion with MVG artifacts, we did not place the CoC in the repo.

### Submitting a pull request

1. [Fork](https://github.com/github/MVG/fork) and clone the repository
2. Create a new branch: `git checkout -b my-branch-name`
3. Make your change
4. Push to your fork and [submit a pull request](https://github.com/github/MVG/compare)
5. Pat yourself on the back and wait for your pull request to be reviewed and merged.
