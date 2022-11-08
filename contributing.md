# Contributing 

After our v.1.1.0 release, the CLI now aims to add more functionality to make it possible to install ports which are essentially stylus themes as well as make some improvements to the end user experience. 

Our current TODO is: 
- [ ] Hooks 
- [ ] Command hooks 
- [ ] Web hooks: To handle `xdg-open`, `open` or equivalent command on Windows. 
- [ ] Better error handling overall (See [#24](https://github.com/catppuccin/cli/issues/24))

### What these points mean 

- We plan on adding `post-install` and `post-uninstall` hooks the CLI. This means that the CLI should be able to run some commands after installing or uninstall a port. 

  - An example of this can be the kitty terminal port. We need to import our colour config file in `~/.config/kitty/kitty.conf` by appending `include flavour.conf` in a user's kitty config. The hooks aim to automate this part of the process as well. 

- We aim to use web hooks for handling of repositories like [catppuccin/github](https://github.com/catppuccin/github) which are userstyle themes. 
  - This hook will use the [browser](https://pkg.go.dev/github.com/pkg/browser) package for this. 
  - This hook will handle protocols like `xdg-open` on Linux, `open` on macOS and the likes on Windows. This should open the user's default browser. 

- For better error handling, we wish to use [caarlos0/log](https://github.com/caarlos0/log) to display better errors to the end user in case any part of the CLI fails. 
  - This issue is currently open at [#24](https://github.com/catppuccin/cli/issues/24)

### Current implementation

- The initial idea for install hooks can be found at [PR #31](https://github.com/catppuccin/cli/pull/31).

### Guidelines for contribution 

- To contribute, fork the repository, create a feature branch (or a fix branch if its a bug) in your fork and make a PR against the main branch. 
- It is usually a good idea to make an issue if its a new feature so that its easier to keep track of the progress. Closing the PR then also closes the issue and keeps the history clean and readable. 
