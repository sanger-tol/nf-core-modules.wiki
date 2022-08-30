### Coordinating with others

Let's not duplicate effort:

- Check the module does not exist in [nf-core or sanger-tol](https://github.com/sanger-tol/nf-core-modules/tree/main/modules)
- Check there is no [pull request](https://github.com/nf-core/modules/pulls) or [issue](https://github.com/nf-core/modules/issues) open for the module.
- Now you are ready to get started. Let everyone know what you want to work on by creating an [issue for a new module](https://github.com/nf-core/modules/issues/new?assignees=&labels=new+module&template=new_module.yml&title=new+module%3A+TOOL%2FSUBTOOL)

![New module issue](https://user-images.githubusercontent.com/86618929/167104879-d708b670-7d6f-4392-a5c8-b5a72eaa8787.png)

### Getting the Git repository

If it's your first module and you don't yet have a checkout of the `sanger-tol` repository:

```bash
git clone git@github.com:sanger-tol/nf-core-modules.git
```

Otherwise, update it:

```bash
cd nf-core-modules
git fetch origin nf-core_master
```

Then create a new branch for your module, from the freshest master branch:

```bash
cd nf-core-modules
# If pushing to sanger-tol/nf-core-modules
git checkout -b <software_tool> origin/main
# If pushing to nf-core/modules
git checkout -b <software_tool> origin/nf-core_master
```

### Writing the module

:information_source: First of all, you need a Conda environment with [Nextflow](https://www.nextflow.io/), [nf-core/tools](https://github.com/nf-core/tools#installation) and [pytest](https://pytest-workflow.readthedocs.io/en/stable/) ([Singularity](https://ssg-confluence.internal.sanger.ac.uk/display/FARM/Singularity) is added to PATH separately). See [Shared Conda environments in Tree of Life](https://ssg-confluence.internal.sanger.ac.uk/display/TOL/Shared+Conda+environments+in+Tree+of+Life) for instructions on how to use the central one or create yours.

Create a module template with the nf-core tool:

```bash
cd nf-core-modules    # if not in there yet
conda activate /software/treeoflife/miniconda3/envs/nf-core_dev
nf-core modules create <software/tool> --dir . --author @github-username --label process_medium --meta
```

In the command, \<software/tool\> can be `samtools/view` or `longranger/align`. If there is no nesting, then just the \<tool\> name, like `fastqc`. If you are not clear, please ask.

If you need help, check our Confluence page with a list of [support resources](https://ssg-confluence.internal.sanger.ac.uk/display/TOL/Nextflow+support+and+documentation).

Happy Coding :woman_technologist: !
