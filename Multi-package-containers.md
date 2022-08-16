Here we will discuss how to create or find multi-package or mulled containers.

# Create multi package containers

1. Edit the [hash.tsv](https://github.com/BioContainers/multi-package-containers/blob/master/combinations/hash.tsv) file
   ```
   #To create container with pretext and samtools
   samtools=1.11,pretextmap=0.1.9
   ```
2. Create a PR. See example: https://github.com/BioContainers/multi-package-containers/pull/2278
3. Ping @bgruening to review the PR
4. Once triggered it will merge automatically.

# Find multi package container

Multi-package containers have random long names, to find this use `nf-core/tools`
```
$ nf-core modules mulled samtools==1.11 pretextmap==0.1.9
mulled-v2-f3591ce8609c7b3b33e5715333200aa5c163aa61:c3fe0c6711d0062519837db1b50d17f6899f65e4-0
```