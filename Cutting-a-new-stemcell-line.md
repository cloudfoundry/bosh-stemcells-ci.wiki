1. Go to [`pipelines/ubuntu-xenial/stemcells.yml`](../pipelines/ubuntu-xenial/stemcells.yml)
1. Copy/paste a new entry, it should look something like:

```yaml
- version: "456.x"
  bosh_agent_version: "2.234"
  branch: "ubuntu-xenial/456.x"
  bump_version: "minor"
  agent_bump_version: "patch"
  agent_promote_from: "456.x"
  agent_metalink_version: '2.234.*'
  agent_branch: "2.234.x"
  agent_initial_version: "2.234.0"
  agent_version_key: "agent-2.234-current-version"
  initial_version: "456.0.0"
  include_alicloud: true
```

Where do all the values come from?

Key | Value
--- | -----
`version` | The latest version to pass through the master branch.
`bosh_agent_version` | The version of the bosh-agent passed into the same stemcell as `version`
`branch` | String formatted "ubuntu-xenial/\<version>.x". Note that you will need to create this branch manually
`bump_version` | "minor" (do not touch)
`agent_bump_version` | "patch" (do not touch)
`agent_promote_from` | String formatted "\<version>.x"
`agent_metalink_version` | String formatted "\<agent version major>.\<agent version minor>.*"
`agent_branch` | String formatted "\<agent version major>.\<agent version minor>.x"
`agent_initial_version` | String formatted "\<agent version major>.\<agent version minor>.0"
`agent_version_key` | String formatted "agent-\<agent version major>.\<agent version minor>-current-version"
`initial_version` | String formatted "\<version>.0.0"
`include_alicloud` | true (do not touch)