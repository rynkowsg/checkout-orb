# debugging

How to see what a checkout gets from CircleCI, and what the orb does with it.

## What the orb prints on its own

Every run of `checkout/checkout` prints its inputs before it clones. Secrets show only whether they are set.

- `Debug variables:` - `DEBUG`, `DEBUG_GIT`, `DEBUG_SSH`
- `SSH variables:` - `CHECKOUT_KEY`, `SSH_PRIVATE_KEY_B64` (set or not), the public key and the paths
- `Checkout vars:` - the values the clone uses: `REPO_URL`, `TRIGGER_REPO_URL`, `REPO_BRANCH`, `REPO_TAG`,
  `REPO_SHA1`, `DEST_DIR`, depths, LFS and submodule flags, `GITHUB_TOKEN` (set or not)

`TRIGGER_REPO_URL` is the URL of the repo that triggered the pipeline. It is `CUSTOM_CIRCLE_REPOSITORY_URL` when that
is set, otherwise `CIRCLE_REPOSITORY_URL`. When `REPO_URL` equals it, the orb takes the branch, tag and SHA from
`CIRCLE_BRANCH`, `CIRCLE_TAG` and `CIRCLE_SHA1`. When they differ, the orb treats the repo as another one and needs
`repo_branch` or `repo_tag`, and `repo_sha1`.

Most checkout problems show up here as an empty `REPO_URL` or as `Missing coordinates to clone the repository`.

### More output

| Switch                     | What it adds                                                         |
|----------------------------|----------------------------------------------------------------------|
| `debug: true` or `DEBUG=1` | `set -x` and the names of all env vars (names only, values stay out) |
| `DEBUG_GIT=1`              | `GIT_TRACE=1` and `GIT_CURL_VERBOSE=1`                               |
| `DEBUG_SSH=1`              | `ssh-add -l` and `ssh-add -L`, i.e. the keys loaded in the agent     |

`DEBUG_GIT` and `DEBUG_SSH` are read from the environment only, e.g. from `environment:` of the job or the step.

> **WARNING:** `DEBUG_GIT=1` prints `git config --list --local`. A GitHub token used for HTTPS sits in the remote URL
> there, so the token lands in the log.

## Reading pipeline values

Pipeline values (`<< pipeline.git.repo_url >>` etc.) are filled in when CircleCI compiles the project config. They do
not depend on env vars, so they still show the repo coordinates when an env var like `CIRCLE_REPOSITORY_URL` comes
empty.

An orb can not read them. `circleci orb validate` checks the orb without a pipeline, and reports every `pipeline.*`
reference as unknown, `pipeline.id` and `pipeline.number` included:

```text
Error calling command: 'debug_pipeline_values'
Unknown variable(s): pipeline.name, pipeline.git.commit.committer_name, ...
```

So this orb has no debug command for them. Put the step below into the project's `.circleci/config.yml`, before the
checkout, so it prints even when the checkout fails. An orb that needs one of these values takes it as a command
parameter, and the project config passes `<< pipeline.* >>` to it.

```yaml
- run:
    name: Debug pipeline values
    # The values go into a quoted heredoc, so the shell prints them as they are. A commit message or a PR title can
    # hold `$(...)` or quotes, and in an `echo` they would run. `\<<` keeps CircleCI from reading `<<` as a parameter.
    command: |
      cat \<<'__PIPELINE_VALUES_END__'
      # pipeline
      pipeline.id=<< pipeline.id >>
      pipeline.number=<< pipeline.number >>
      pipeline.name=<< pipeline.name >>
      pipeline.definition.id=<< pipeline.definition.id >>
      pipeline.integration_source=<< pipeline.integration_source >>
      # project
      pipeline.project.type=<< pipeline.project.type >>
      pipeline.project.slug=<< pipeline.project.slug >>
      pipeline.project.url=<< pipeline.project.url >>
      pipeline.project.git_url=<< pipeline.project.git_url >>
      # git
      pipeline.git.branch=<< pipeline.git.branch >>
      pipeline.git.branch.is_default=<< pipeline.git.branch.is_default >>
      pipeline.git.tag=<< pipeline.git.tag >>
      pipeline.git.revision=<< pipeline.git.revision >>
      pipeline.git.base_revision=<< pipeline.git.base_revision >>
      pipeline.git.repo_url=<< pipeline.git.repo_url >>
      pipeline.git.ssh_checkout_url=<< pipeline.git.ssh_checkout_url >>
      pipeline.git.repo_owner=<< pipeline.git.repo_owner >>
      pipeline.git.repo_name=<< pipeline.git.repo_name >>
      pipeline.git.repo_id=<< pipeline.git.repo_id >>
      # commit
      pipeline.git.commit.url=<< pipeline.git.commit.url >>
      pipeline.git.commit.subject=<< pipeline.git.commit.subject >>
      pipeline.git.commit.body=<< pipeline.git.commit.body >>
      pipeline.git.commit.author_name=<< pipeline.git.commit.author_name >>
      pipeline.git.commit.author_email=<< pipeline.git.commit.author_email >>
      pipeline.git.commit.author_login=<< pipeline.git.commit.author_login >>
      pipeline.git.commit.author_provider_id=<< pipeline.git.commit.author_provider_id >>
      pipeline.git.commit.author_avatar_url=<< pipeline.git.commit.author_avatar_url >>
      pipeline.git.commit.author_date=<< pipeline.git.commit.author_date >>
      pipeline.git.commit.committer_name=<< pipeline.git.commit.committer_name >>
      pipeline.git.commit.committer_email=<< pipeline.git.commit.committer_email >>
      pipeline.git.commit.committer_login=<< pipeline.git.commit.committer_login >>
      pipeline.git.commit.committer_provider_id=<< pipeline.git.commit.committer_provider_id >>
      pipeline.git.commit.committer_date=<< pipeline.git.commit.committer_date >>
      # config
      pipeline.config_source=<< pipeline.config_source >>
      pipeline.config.repository.name=<< pipeline.config.repository.name >>
      pipeline.config.repository.url=<< pipeline.config.repository.url >>
      pipeline.config.file_path=<< pipeline.config.file_path >>
      pipeline.config.file_type=<< pipeline.config.file_type >>
      pipeline.config.ref=<< pipeline.config.ref >>
      pipeline.config.sha=<< pipeline.config.sha >>
      # trigger
      pipeline.trigger.id=<< pipeline.trigger.id >>
      pipeline.trigger.type=<< pipeline.trigger.type >>
      pipeline.trigger.received_at=<< pipeline.trigger.received_at >>
      pipeline.schedule.id=<< pipeline.schedule.id >>
      pipeline.schedule.name=<< pipeline.schedule.name >>
      # event
      pipeline.event.name=<< pipeline.event.name >>
      pipeline.event.action=<< pipeline.event.action >>
      pipeline.event.circleci_actor_id=<< pipeline.event.circleci_actor_id >>
      pipeline.event.provider_actor_id=<< pipeline.event.provider_actor_id >>
      pipeline.event.provider_login=<< pipeline.event.provider_login >>
      pipeline.event.pull_request.base.ref=<< pipeline.event.pull_request.base.ref >>
      pipeline.event.context.github.pr_url=<< pipeline.event.context.github.pr_url >>
      pipeline.event.context.stack.position=<< pipeline.event.context.stack.position >>
      pipeline.event.context.stack.size=<< pipeline.event.context.stack.size >>
      pipeline.event.context.stack.base.ref=<< pipeline.event.context.stack.base.ref >>
      # event: github push
      pipeline.event.github.ref=<< pipeline.event.github.ref >>
      pipeline.event.github.after=<< pipeline.event.github.after >>
      pipeline.event.github.head_commit.url=<< pipeline.event.github.head_commit.url >>
      # event: github pull request
      pipeline.event.github.pull_request.number=<< pipeline.event.github.pull_request.number >>
      pipeline.event.github.pull_request.title=<< pipeline.event.github.pull_request.title >>
      pipeline.event.github.pull_request.url=<< pipeline.event.github.pull_request.url >>
      pipeline.event.github.pull_request.draft=<< pipeline.event.github.pull_request.draft >>
      pipeline.event.github.pull_request.merged=<< pipeline.event.github.pull_request.merged >>
      pipeline.event.github.pull_request.base.ref=<< pipeline.event.github.pull_request.base.ref >>
      pipeline.event.github.pull_request.base.sha=<< pipeline.event.github.pull_request.base.sha >>
      pipeline.event.github.pull_request.head.ref=<< pipeline.event.github.pull_request.head.ref >>
      pipeline.event.github.pull_request.head.sha=<< pipeline.event.github.pull_request.head.sha >>
      pipeline.event.github.label.name=<< pipeline.event.github.label.name >>
      pipeline.event.github.comment.body=<< pipeline.event.github.comment.body >>
      # event: github sender and repository
      pipeline.event.github.sender.type=<< pipeline.event.github.sender.type >>
      pipeline.event.github.sender.login=<< pipeline.event.github.sender.login >>
      pipeline.event.github.sender.avatar_url=<< pipeline.event.github.sender.avatar_url >>
      pipeline.event.github.repository.name=<< pipeline.event.github.repository.name >>
      pipeline.event.github.repository.owner.login=<< pipeline.event.github.repository.owner.login >>
      pipeline.event.github.repository.url=<< pipeline.event.github.repository.url >>
      __PIPELINE_VALUES_END__
```

The list follows <https://circleci.com/docs/guides/orchestrate/pipeline-variables/>. It leaves out deprecated values
and the GitLab-only, deploy-only and custom-webhook ones. Trim it to what you need:

- Each value is compiled into the config, and a value CircleCI does not know fails the whole config. The local
  `circleci config validate` (CLI 1.23.0) reports `pipeline.git.ssh_checkout_url` and `pipeline.project.url` as
  unknown, for example. When the config fails on a value, remove its line.
- Values that do not apply to the integration or the event come empty, e.g. `pipeline.event.github.*` outside
  GitHub App pipelines.

For a checkout, these are usually enough:

| Value                           | What it is                                    |
|---------------------------------|-----------------------------------------------|
| `pipeline.git.repo_url`         | URL of the repo the pipeline was triggered by |
| `pipeline.git.ssh_checkout_url` | the same repo as an SSH URL                   |
| `pipeline.project.git_url`      | URL of the project's repo                     |
| `pipeline.git.branch`           | branch, empty for a tag                       |
| `pipeline.git.tag`              | tag, empty for a branch                       |
| `pipeline.git.revision`         | SHA of the commit to check out                |
| `pipeline.git.commit.url`       | link to the commit on the forge               |
| `pipeline.project.url`          | link to the project on the forge              |

## Reading env vars

Built-in env vars are set in the job, so a plain shell step reads them. The list follows
<https://circleci.com/docs/reference/variables/>.

```yaml
- run:
    name: Debug env vars
    command: |
      # CIRCLE_OIDC_TOKEN, _V2 and _V3 are left out. They are signed tokens that can assume cloud roles.
      for v in \
        CI \
        CIRCLECI \
        CIRCLE_BRANCH \
        CIRCLE_BUILD_NUM \
        CIRCLE_BUILD_URL \
        CIRCLE_JOB \
        CIRCLE_NODE_INDEX \
        CIRCLE_NODE_TOTAL \
        CIRCLE_ORGANIZATION_ID \
        CIRCLE_PIPELINE_ID \
        CIRCLE_PR_NUMBER \
        CIRCLE_PR_REPONAME \
        CIRCLE_PR_USERNAME \
        CIRCLE_PROJECT_ID \
        CIRCLE_PROJECT_REPONAME \
        CIRCLE_PROJECT_USERNAME \
        CIRCLE_PULL_REQUEST \
        CIRCLE_PULL_REQUESTS \
        CIRCLE_REPOSITORY_URL \
        CIRCLE_SHA1 \
        CIRCLE_TAG \
        CIRCLE_USERNAME \
        CIRCLE_WORKFLOW_ID \
        CIRCLE_WORKFLOW_JOB_ID \
        CIRCLE_WORKFLOW_WORKSPACE_ID \
        CIRCLE_WORKING_DIRECTORY \
        CUSTOM_CIRCLE_REPOSITORY_URL; do
        # printenv fails for an unset variable, so `|| true` prints it as empty.
        printf '%s=%s\n' "${v}" "$(printenv "${v}" || true)"
      done
```

Avoid `env` or `printenv` without a name. They print every secret in the job, the OIDC tokens and `CHECKOUT_KEY`
included.

The env vars the orb reads from CircleCI:

| Env var                        | Used for                                                                  |
|--------------------------------|---------------------------------------------------------------------------|
| `CUSTOM_CIRCLE_REPOSITORY_URL` | URL of the triggering repo; takes precedence over `CIRCLE_REPOSITORY_URL` |
| `CIRCLE_REPOSITORY_URL`        | URL of the triggering repo                                                |
| `CIRCLE_BRANCH`                | branch to check out, when cloning the triggering repo                     |
| `CIRCLE_TAG`                   | tag to check out, when cloning the triggering repo                        |
| `CIRCLE_SHA1`                  | commit to check out, when cloning the triggering repo                     |
| `CIRCLE_WORKING_DIRECTORY`     | default destination                                                       |
| `CHECKOUT_KEY`                 | SSH private key, e.g. an SSH identity added to the project in CircleCI    |
| `SSH_PRIVATE_KEY_B64`          | SSH private key in base64, e.g. from a context                            |
| `GITHUB_TOKEN`                 | token for HTTPS clones from GitHub                                        |

Two things get in the way when reading them:

- **Masking.** CircleCI replaces the values of project env vars and context vars with `********` in the log. A URL
  set in `CUSTOM_CIRCLE_REPOSITORY_URL` shows up masked, both in the step above and in the orb's `Checkout vars:`.
  Compare it with `pipeline.git.repo_url` to see what it holds.
- **Built-ins win.** A project env var named like a built-in one, e.g. `CIRCLE_REPOSITORY_URL`, is set before the
  built-ins and gets overwritten by them. The `Preparing environment variables` step lists it masked, yet the job sees
  the built-in value, even an empty one. This is why the orb reads `CUSTOM_CIRCLE_REPOSITORY_URL`.
