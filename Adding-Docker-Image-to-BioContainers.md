### Setup
- [Create an issue](https://github.com/BioContainers/containers/issues/new) on [`BioContainers/containers`](https://github.com/BioContainers/containers)

- Fork the [`BioContainers/containers`](https://github.com/BioContainers/containers) repository

- Clone the forked repository locally

```
git clone git@github.com:<username>/containers.git
```

- Create a new branch

```
cd containers/
git checkout -b <new_branch>
```

### Adding your files
- Instructions for create dockerfile: https://docs.docker.com/get-started/

- Add your Dockerfile

```
mkdir -p <software>
cp <dockerfile> <software>/<dockerfile>
```

- Create a commit

```
git commit -a -m "<Commit message>"
```

- Push changes to remote

```
git push
```

### Getting changes incorporated
- Create a PR to [`BioContainers/containers`](https://github.com/BioContainers/containers)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ℹ️ Make sure to include `Closes #<Issue>`

- You can message us (ps22) or contact [BioContainers on Gitter](https://gitter.im/biocontainers/Lobby) to get details on merge status