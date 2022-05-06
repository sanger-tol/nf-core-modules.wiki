1. Linting
```
nf-core modules lint <software/tool> --dir .
```
Repeat the above command till you have all errors resolved.

2. Testing
```
TMPDIR=~ PROFILE=singularity pytest --tag <software/tool> --symlink --keep-workflow-wd --git-aware
```

3. Staging
```
git add ./modules/<software_tool> ./tests/modules/<software_tool> ./tests/config/pytest_modules.yml
```

4. Commit changes
```
git commit -m "Adding module for <software/tool>. Closes #<issue_number>.
```

5. Push changes
```
git push -u origin <branch_name>
```

6. Create PR
- Go to https://github.com/sanger-tol/nf-core-modules
- 
 