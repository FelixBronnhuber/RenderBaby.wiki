# How to get started as a developer
## Get the code
``` bash
git clone git@github.com:FelixBronnhuber/RenderBaby.git
cd Renderbaby
```
## Install the rust tool chain
[Get rust for your os](https://rust-lang.org/tools/install/)
## Install Git Hooks
Run script provided in `./ci/add-git-hooks.sh`
``` bash
sudo bash ./ci/add-git-hooks.sh
```
You might also have to change the permissions on `ci/git-hooks/pre-commit.sh` and `ci/git-hooks/pre-push.sh`
``` bash
chmod +x ./ci/git-hooks/pre-commit.sh
chmod +x ./ci/git-hooks/pre-push.sh
```
The git hooks perform auto formatting on commits and check if pushes meet coding standards. You can omit the check with
``` bash
git push --no-verify
```
Only do this if you are sure that you want to push substandard code, p.e. if you push so someone else will take care of the problems
## Rust Log levels
This project used log and env_logger. Set the maximum [log::level](https://docs.rs/log/latest/log/enum.Level.html) that is logged with
```
RUST_LOG=info
```
or on PWS:
```
$env:RUST_LOG="info"
```
## Find a issue
See also the [scrum project](https://github.com/users/FelixBronnhuber/projects/2)

You can also read more about the project on this wiki.


