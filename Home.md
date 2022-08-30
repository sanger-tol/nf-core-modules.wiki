### Repository organisation

The main branch of our repository is called `main`, following the new GitHub convention, as opposite to `master` in [nf-core/modules](https://github.com/nf-core/modules).
`main` includes all sanger-tol and nf-core modules, while nf-core_master is kept in sync with master@nf-core/modules thanks to a `git merge` that runs every night. Therefore, you only need to consider this repository for your work, not the nf-core one.

### Access

- The repository is public: everyone has read access,
- Only Informatics Infrastructure can push to the main branch (and therefore merge pull-requests),
  - :bulb: This will likely change to a set of vetted Nextflow reviewers,
- ToLA and Informatics Infrastructure have write access to the rest of the repository, i.e. all can create branches for new modules.

### Docker repositories

Docker images are likely to be found there:

- https://biocontainers.pro/registry
- https://quay.io/organization/sanger-tol
- https://github.com/orgs/sanger-tol/packages
- https://gitlab.internal.sanger.ac.uk/tol-it/software/docker-images/container_registry/

### Contributing

- [Decision Tree](https://ssg-confluence.internal.sanger.ac.uk/display/TOL/Decision+trees+for+software+and+pipelines) – Overall choices
- [Getting Started](https://github.com/sanger-tol/nf-core-modules/wiki/Getting-started) – Initialising your work environment
- [Merge Requests](https://github.com/sanger-tol/nf-core-modules/wiki/Merge-requests) – Contributing

### Resources

- [Support & Documentation](https://ssg-confluence.internal.sanger.ac.uk/display/TOL/Nextflow+support+and+documentation) – List of materials to learn Nextflow, and where to get help

### Contact Us

- Email: tol-it@
- Slack: [SangerTreeofLife #pipelines](https://sangertreeoflife.slack.com/archives/C02V3F79EMC)
- DM: Priyanka (ps22) or Matthieu (mm49)
