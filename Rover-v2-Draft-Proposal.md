Design and agree the top two (maybe deeper) levels of commands in the new CLI, e.g. `rover landingzone list`

Proposed command structure is
- `landingzone`
  - `run` - plan, apply and test
  - `apply` - plan, apply
  - `plan` - plan only _(BenC: I suggest we add this)_
  - `test` - initiates a terratest execution
  - `destroy` - destroy
  - `validate` - validate
  - `format` - format
  - `list` - replaces current --landingzone operation to list deployed zones
  - `fetch` - replaces current --clone operation

- `launchpad` - It is felt that this is such a special case it should be it's own command
  - `run` - plan, apply and test
  - `apply` - plan, apply
  - `plan` - plan only _(BenC: I suggest we add this)_
  - `test` - initiates a terratest execution
  - `destroy` - destroy, with special handling for destroying a launchpad
  - `validate` - validate
  - `format` - format
- `walkthrough` - Initiate a rover walkthrough to set up an initial project scaffold.
- `workspace` - Wrapper to call terraform workspace commands, is this really required?
- `terraform` - Drop down and run an arbitrary terraform command but under the rover context e.g. logged in user creds etc
- `login` - Will be a stub, I see no value in duplicating az login behaviour
- `logout` - Will be a stub for now, I see no value in duplicating az logout behaviour
- `ci`
  - `{tool}` - name of the specific ci task/tool to run from ci_task definitions, dynamically discovered
- `cd`
  - `run` - plan, apply and test
  - `apply` - plan, apply
  - `plan` - plan only _(BenC: I suggest we add this)_
  - `test` - initiates a terratest execution
  - `destroy` - destroy, with special handling for destroying a launchpad  
  Flags:
    - `--level` specify desired level to deploy to
    - `--symphony-config` Symphony YAML config file

The split between `landingzone` and `launchpad` is a trade off. There will be many shared flags between these commands so on one hand it feels like making launchpad mode a flag e.g. `--launchpad` (as it currently is in rover) but that obscures critical functionally, and giving it space at the top level. Any shared flags and shared implementation (e.g. plan or apply operations) will need to be factored out

Agree on global flags
- `--log-level` Specify the desired log level.
- `--cloud` Name of the specific Azure Cloud. _(BenC: should this be global? what if I'm just running an init or fmt?)_
- `--base-path` Starting path for symphony. _(BenC: this should not be a global flag it only applies to CI and CD commands)_
- `--debug` Switch on extra debug info. _(BenC: this has already been implemented)_
- `--help`
- `--version` _(BenC: this has already been implemented)_
- `--config` _(BenC: Loads in rover.yaml config, it remains to be seen if a dedicated rover config file is required, it has been supporting the spike/experiment efforts so far)_

Notes:
* Rovergo should support relative paths and work regardless of where the rover tool is installed. _(BenC: done, but ongoing)_
* Rovergo should not be required to be in /tf/rover. _(BenC: Done)_
* Support for Devcontainer and Code Space should be maintained. _(BenC: I don't expect this to change, but the dockerfile and devcontainer will need work, & simplifying)_
* Rovergo should have a complete set of unit test and integration tests.
* Installable binary with `go get` and `curl https://raw.githubusercontent.com/aztfmod/rovergo/install.sh | bash`
* Binaries for Linux, Windows and MacOS _(BenC: Done using goreleaser)
* Rovergo CI pipeline and PR workflow.  _(BenC: Done)_

Questions:
* Should we support legacy rover commands or make this a clean break?

See Task #9 for implementing these as stubs so we have a functional CLI with implementation we can plug in as we go along

```bash
# old syntax
rover -lz $CAF_DIR/caf_modules/landingzones/caf_launchpad \
  -launchpad \
  -var-folder $CAF_DIR/config_launchpad/level0/launchpad \
  -parallelism 30 \
  -level level0 \
  -env ${caf_environment} \
  -a apply

# *** New syntax (ACTUAL as of 4th June) ***
# Note - No need to specify caf_landingzone or caf_solution in source path
# Note - With launchpad command level0 is assumed
rover launchpad run \
      --source $CAF_DIR/landingzones \
      --config-path $CAF_DIR/configs/level0/launchpad \
      --environment demo \
      --action apply

rover launchpad run \
      --source $CAF_DIR/landingzones \
      --config-path $CAF_DIR/configs/level0/launchpad \
      --environment demo \
      --action destroy

rover landingzone run \
      --source $CAF_DIR/landingzones \
      --config-path $CAF_DIR/configs/level1/foundation \
      --environment demo \
      --level level1 \
      --action apply

# Some example CD commands (PROPOSED)

CD actions / modes:
  - run : plan, apply and test (default)
  - apply: plan, apply
  - test: perform test
  - destroy: remove

## Symphony yaml defaults to current folder.

rover cd                          # deploy all
rover cd apply --level level0     # deploy level0
rover cd apply --level level1     # deploy level1
rover cd apply --level level2     # deploy level1
rover cd apply --level level3     # deploy level1
rover cd apply --level level4     # deploy level1

## Optional: pass in symphony yaml path.

rover cd --config=all/symphony.yml                              # deploy all
rover cd apply --level level0 --config=launchpad/symphony.yml   # deploy level0, note launchpad mode determined by launchpad:true in symphony.yml
rover cd apply --level level1 --config=platform/symphony.yml    # deploy level1
rover cd apply --level level2 --config=platform/symphony.yml    # deploy level1
rover cd apply --level level3 --config=solution/symphony.yml    # deploy level1
rover cd apply --level level4 --config=solution/symphony.yml    # deploy level1

rover cd --config=all/symphony.yml                                # destroy all
rover cd destroy --level level0 --config=launchpad/symphony.yml   # destroy level0
rover cd destroy --level level1 --config=platform/symphony.yml    # destroy level1
rover cd destroy --level level2 --config=platform/symphony.yml    # destroy level1
rover cd destroy --level level3 --config=solution/symphony.yml    # destroy level1
rover cd destroy --level level4 --config=solution/symphony.yml    # destroy level1

rover cd --config=all/symphony.yml                             # test all
rover cd test --level level0 --config=launchpad/symphony.yml   # test level0
rover cd test --level level1 --config=platform/symphony.yml    # test level1
rover cd test --level level2 --config=platform/symphony.yml    # test level1
rover cd test --level level3 --config=solution/symphony.yml    # test level1
rover cd test --level level4 --config=solution/symphony.yml    # test level1#


```