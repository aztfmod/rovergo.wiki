Current working draft, this up for discussion and not fixed. This will be amended pending further input

```yaml
symphonyVersion: 2

# The CAF environment name
environment: benc

# We can use YAML aliases to save repetition 
aliases: &lzPath samples/ref-app/caf_modules/landingzones

# It is critical that this matches the container names in launchpad storage_accounts.tfvars
workspace: tfstate

levels:
  - level: level0
    launchpad: true
    type: platform
    stacks:
      - stack: lp
        landingZonePath: *lzPath 
        configurationPath: ./local/configs/level0/launchpad
  - level: level1
    type: platform # What is this key for?
    stacks:
      - stack: web
        landingZonePath: *lzPath 
        configurationPath: ./local/configs/level1/web
        tfState: web-state 
      - stack: test
        landingZonePath: *lzPath 
        configurationPath: ./local/configs/level1/test
        # tfState key is optional in v2, and the stack name is used instead 
```

Major changes:
- Addition of version field
- move landingZonePath to top level, not inside a stack