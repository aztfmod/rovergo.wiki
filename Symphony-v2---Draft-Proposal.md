Current working draft, this up for discussion and not fixed. This will be amended pending further input

```yaml
symphonyVersion: 2

# The CAF environment name
environment: benc

# The path to the CAF landingzones repo
landingZonePath: /home/ben/proj/aztfmod/landingzones

# It is critical that this matches the container names in launchpad storage_accounts.tfvars
workspace: tfstate

levels:
  - level: level0
    launchpad: true
    stacks:
      - stack: lp
        configurationPath: ./local/configs/level0/launchpad
  - level: level1
    stacks:
      - stack: web
        configurationPath: ./local/configs/level1/web
      - stack: test
        configurationPath: ./local/configs/level1/test
```

Major changes:
- Addition of version field
- move landingZonePath to top level, not inside a stack