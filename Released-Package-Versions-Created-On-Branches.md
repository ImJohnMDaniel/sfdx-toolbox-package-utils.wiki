When you build a package version, you have the option to specify the `--branch` flag.  The `toolbox:package:dependencies:manage` command assumes that, when it searches out for the latest "released" package version, that the branch for those released package versions would be NULL.  

If your build process assigns a "Branch" to package version that will eventually be promoted to "released", then you can adjust the default behavior of the command to search for released package versions on those branches in addition to the a branch specification of NULL.

The way to make this happen is to add the following JSON snippet to the `sfdx-project.json` file for the project.

```
  "plugins": {
    "toolbox": {
      "package": {
        "brancheswithreleasedversions": [
          "main",
          "branchname2",
          "branchname3"
        ]
      }
    }
  },
```
Note: The above entry in the project's `sfdx-project.json` file would instruct the `toolbox:package:dependencies:manage` command to also consider branches "main", "branchname2", and "branchname3" in addition to branch NULL when it searches for the released versions.

One limitation is that you are specifying these additional branch names in the **_current project_**.  The assumption is that upstream dependencies from your DevHub would all be using the same branch name for released versions. 