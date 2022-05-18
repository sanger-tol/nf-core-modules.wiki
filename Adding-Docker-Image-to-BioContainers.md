### Setup

- [Create an issue](https://github.com/BioContainers/containers/issues/new) on [`BioContainers/containers`](https://github.com/BioContainers/containers)

- Fork the [`BioContainers/containers`](https://github.com/BioContainers/containers) repository

- Clone the forked repository locally

```bash
git clone git@github.com:<username>/containers.git
```

- Create a new branch

```bash
cd containers/
git checkout -b <new_branch>
```

### Adding your files

- Instructions for create dockerfile: <https://docs.docker.com/get-started/>

- Add your Dockerfile

```bash
mkdir -p <software>
cp <dockerfile> <software>/<dockerfile>
```

- Create a commit

```bash
git commit -a -m "<Commit message>"
```

- Push changes to remote

```vash
git push
```

### Getting changes incorporated

- Create a PR to [`BioContainers/containers`](https://github.com/BioContainers/containers)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; :information_source: Make sure to include `Closes #<Issue>`

- You can message us (ps22) or contact [BioContainers on Gitter](https://gitter.im/biocontainers/Lobby) to get details on merge status