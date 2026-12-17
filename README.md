# git-repo-manager

A CLI tool to help manage local git repos.

## Roadmap

- [x] list: find local repos
- [x] status: show `git status` of local repos
- [x] ahead: show which local branches are ahead of their remotes
- [ ] prune: delete local repos that are not ahead of any remotes
  - [ ] old: filter by date
  - [ ] interactive: y/n for each option
  - [ ] dry run: don't change, but indicate what would be pruned
