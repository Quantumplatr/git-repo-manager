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
- [ ] Return codes
  - e.g. return 1 if `gitmng ahead` finds any repos that are ahead. 0 otherwise
  - Intention is to report whether or not everything is pushed
- [ ] install script
  - [x] Simple install
  - [ ] Other OSes
    - Refs:
      - Zoxide install script
- [ ] Zoxide-like tracking. If a git repo is `cd`'d into, remember it.
  - [ ] List vs search. Distinguish between actions on known repos vs searching for repos.

## Install

There is a very simple [install script](install).
It just links [the main script](gitmng) to `/usr/local/bin`.
This obviously only works if you have `/usr/local/bin`.
Note that it does not update your `$PATH`.
Likely requires `sudo`.
