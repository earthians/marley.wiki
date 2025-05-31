## Reason for the change in branching

Like Frappe HR and other apps dependent on ERPNext, Marley Health has also introduced similar branching and versioning.

From now on the `version-15` branch of Marley Health will be compatible with ERPNext's `version-15` branch. This branch has been named `version-15` to keep it consistent with Frappe & ERPNext's.

## Compatibility

In order to continue the convention of introducing breaking changes in `develop`, the branch compatibility will be as follows:

| Frappe's Branch | Marley Health's Branch |
|-----------------|------------------------|
| version-14      | version-14             |
| version-15      | version-15             |
| develop         | develop                |


- **If you are on `version-15` of ERPNext**: Some manual intervention will be required to switch Marley Health to the stable branch (steps mentioned below). If you are using Frappe/ERPNext v15 and Marley Health's v16(develop), then a patch will stop your migration and ask you to switch the branch before migrating.

- **If you are on develop branch of ERPNext**: You don't need to do anything.

## New PRs and cloning:

- A new branch called `version-15-hotfix` will serve as the staging area for code that is pending to be released into version-15 (similar to ERPNext). All pull requests intended for `version-15` need to be made to this branch.

- The `develop` branch of Marley Health will continue to be compatible with ERPNext/Frappe's develop branch. 

- `develop` will also be the default branch for all new clones (bench get-app ...). If you want to clone and install a stable version of Marley Health, you will have to use the --branch flag like so:

`bench get-app https://github.com/earthians/marley.git --branch version-15`

## Steps to switch to the desired branch from the `develop` branch

### For general users

Execute the following commands from your bench directory (e.g. `frappe-bench`):

```
bench switch-to-branch version-15 health # version-15-hotfix if you wish to switch to the hotfix branch
```

And then proceed with the migration with 

`bench --site [sitename] migrate`
or 
`bench update`

### For Frappe Cloud Users

For all the benches (public/private) using Frappe version-15, Marley Health's branch has been changed to `version-15` already. They will receive an update for the site.

Make sure you select `version-15` for new production sites.
Just for reference, here is how you can switch branch on FC from **Bench > Apps**:

- Click on the menu against the Marley Health app and **Change Branch**. 

  <img width="1440" alt="change-branch" src="https://user-images.githubusercontent.com/48046415/225239114-6683e043-aec5-4e01-9af8-b3d0167ef0f0.png">

- Select `version-15` and update your bench and sites

  <img width="1440" alt="change-branch-2" src="https://user-images.githubusercontent.com/48046415/225239143-fd489e39-608a-476a-b980-bf16a5cdb706.png">