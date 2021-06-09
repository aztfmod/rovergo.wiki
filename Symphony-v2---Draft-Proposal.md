Current working draft, this up for discussion and not fixed. This will be amended pending further input

```yaml
symphonyVersion: 2

# The CAF environment name
environment: benc

# It is critical that this matches the container names in launchpad storage_accounts.tfvars
workspace: tfstate

levels:
  - level: level0
    launchpad: true
    type: platform
    stacks:
      - stack: lp
        landingZonePath: /home/ben/proj/aztfmod/landingzones # Landing zone path should be in the stack. This is because when deploying via automation, the stacks , or levels will be in different repos entirely. This allows for more granular authorization.
        configurationPath: ./local/configs/level0/launchpad
  - level: level1
    type: platform # What is this key for?
    stacks:
      - stack: web
        landingZonePath: /home/ben/proj/aztfmod/landingzones
        configurationPath: ./local/configs/level1/web
        tfState: web-state 
      - stack: test
        landingZonePath: /home/ben/proj/aztfmod/landingzones
        configurationPath: ./local/configs/level1/test
        # tfState key is optional in v2, and the stack name is used instead 
```

Major changes:
- Addition of version field
- move landingZonePath to top level, not inside a stack