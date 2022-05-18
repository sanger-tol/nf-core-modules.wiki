1. [Create an issue](https://github.com/BioContainers/containers/issues/new) on [`BioContainers/containers`](https://github.com/BioContainers/containers)

2. Fork the [`BioContainers/containers`](https://github.com/BioContainers/containers) repository

3. Clone the forked repository locally

```
git clone git@github.com:<username>/containers.git
```

4. Create a new branch

```
cd containers/
git checkout -b <new_branch>
```

5. Add your Dockerfile

> Instructions for create dockerfile: https://docs.docker.com/get-started/

```
mkdir -p <software>
cp <dockerfile> <software>/<dockerfile>
```

6. Create a commit

```
git commit -a -m "<Commit message>"
```

7. Push changes to remote

```
git push
```

8. Create a PR to [`BioContainers/containers`](https://github.com/BioContainers/containers)

ℹ️ Make sure to include `Closes #<Issue>`

9. You can message us (ps22) or contact [BioContainers on Gitter](https://gitter.im/biocontainers/Lobby) to get details on merge status