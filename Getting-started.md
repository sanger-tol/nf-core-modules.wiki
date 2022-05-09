1. Let us know what you want to work on
- Check the module does not exist in [nf-core or sanger-tol](https://github.com/sanger-tol/nf-core-modules/tree/main/modules)
- Check there is no [pull request](https://github.com/nf-core/modules/pulls) or [issue](https://github.com/nf-core/modules/issues) open for the module.
- Now you are ready to get started. Create an [issue for a new module](https://github.com/sanger-tol/nf-core-modules/issues/new?assignees=&labels=new+module&template=new_module.yml&title=new+module%3A+TOOL%2FSUBTOOL)

![New module issue](https://user-images.githubusercontent.com/86618929/167104879-d708b670-7d6f-4392-a5c8-b5a72eaa8787.png)

2. Clone
```
git clone git@github.com:sanger-tol/nf-core-modules.git
```

3. Create a branch
```
cd nf-core-modules
git checkout -b <software_tool> origin/nf-core_master
```

4. Create a module template
```
conda activate /software/treeoflife/miniconda3/envs/nf-core_dev
nf-core modules create <software/tool> --dir . --author @github-username --label process_medium --meta
# <software/tool> can be `samtools/view` or `longranger/align`. If there is no nesting, then just the <tool> name, like `fastqc`. If you are not clear, please ask.
```

5. Happy Coding 👩‍💻
- Writing modules: https://nf-co.re/docs/contributing/modules
- Learning resources: https://www.nextflow.io/blog/2022/learn-nextflow-in-2022.html.