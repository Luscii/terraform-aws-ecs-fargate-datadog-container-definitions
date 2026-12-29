---
name: luscii-ecs-fargate-datadog-container-definitions
description: Makes the Datadog container definitions for an AWS ECS Fargate task, being the Agent, a Fluent Bit log router and optionally workload security, plus what the application container needs to send traces, metrics and logs. Use it when a Fargate service must report to Datadog, when changing or filtering which logs go there, when logs or traces don't arrive, or when reviewing any of these. It creates no task definition, service or role.
license: MIT
---

# Using the Datadog container definitions module

The module returns container definitions and settings. You put them in your own task
definition. It creates only the secret for the API key and, with your own log rules,
the files with those rules in S3.

## Example

```hcl
module "datadog" {
  source  = "registry.connectstudios.com/luscii/ecs-fargate-datadog-container-definitions/aws"
  version = "~> 0.1.20"

  context          = module.label.context
  service_name     = "orders"
  service_version  = var.image_tag
  ecs_cluster_name = var.cluster_name
  site             = "datadoghq.eu"

  api_key = {
    value_from_arn = var.datadog_api_key_arn
  }

  agent_environment      = [] # the default is one entry without a name
  agent_cpu              = 256
  agent_memory_limit_mib = 512

  log_collection = {
    enabled = true
    fluentbit_config = {
      log_driver_configuration = {
        host_endpoint = "http-intake.logs.datadoghq.eu" # doesn't follow from site
        service_name  = "orders"
        source_name   = "nodejs"
        tls           = true
        compress      = "gzip"
      }
      log_router_log_configuration = {
        logDriver = "awslogs"
        options = {
          "awslogs-group"         = var.log_group_name
          "awslogs-region"        = "eu-central-1"
          "awslogs-stream-prefix" = "log-router"
        }
      }
    }
  }
}

resource "aws_ecs_task_definition" "this" {
  family                   = "orders"
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = 1024
  memory                   = 2048
  execution_role_arn       = aws_iam_role.execution.arn
  task_role_arn            = aws_iam_role.task.arn

  container_definitions = jsonencode(concat(
    module.datadog.datadog_containers,
    [{
      name      = "app"
      image     = "${var.image}:${var.image_tag}"
      essential = true

      environment      = module.datadog.container_environment_variables
      mountPoints      = module.datadog.container_mount_points
      dependsOn        = module.datadog.container_depends_on
      dockerLabels     = module.datadog.container_docker_labels
      logConfiguration = module.datadog.container_log_configuration
    }]
  ))

  dynamic "volume" {
    for_each = module.datadog.task_definition_volumes
    content {
      name = volume.value.name
    }
  }
}

resource "aws_iam_role_policy" "execution_datadog" {
  name   = "datadog"
  role   = aws_iam_role.execution.id
  policy = module.datadog.task_execution_role_policy_json # read the API key, pull images
}

resource "aws_iam_role_policy" "task_datadog" {
  name   = "datadog"
  role   = aws_iam_role.task.id
  policy = module.datadog.task_role_policy_json # the router reads its rules in S3
}
```

`module.label` is a CloudPosse label (`cloudposse/label/null`), which is what the
module expects. The task's CPU and memory must cover the Datadog containers too.

It needs Terraform 1.5 and version 6 of the AWS provider, or later. The module itself says
1.3, but that is too low.

## Inputs

| Input | What it does |
|---|---|
| `service_name`, `service_version` (required) | The service and version that Datadog shows. |
| `stage` | The environment that Datadog shows. By default the context's `stage`. |
| `ecs_cluster_name` | The cluster's **name**, not its ARN. In practice required: without it, the plan fails. |
| `api_key` | `value_from_arn` for an existing secret, or `value` to create one. In practice required: without it, the plan fails or warns, and nothing arrives. |
| `kms_key_id` | Required with `api_key.value`. |
| `site` | `datadoghq.com` by default. Ours is `datadoghq.eu`. |
| `context`, `attributes` | For the names of the secret and the S3 files. |
| `agent_cpu`, `agent_memory_limit_mib` | Limits for the Agent. None by default. |
| `agent_essential` | `false` by default, so the task survives when the Agent stops. |
| `agent_environment` | More variables for the Agent, as `[{ name, value }]`. Always set it, if only to `[]`: the default adds an entry without a name, which ECS may refuse. |
| `agent_tags` | Tags for everything the Agent and the router send: `"team:x, type:api"`. |
| `apm`, `dogstatsd` | Traces and metrics. On by default, through a socket. |
| `log_collection` | Logs. **Off** by default. |
| `log_config_parsers`, `log_config_filters`, `log_config_file_format`, `s3_config_bucket` | Your own log rules. See below. |
| `agent_image`, `log_router_image`, `cws_image`, each with a `…_tag` | Other images or versions. With `pull_cache_prefix`, they come through an ECR pull-through cache rule, which must exist. `latest` is refused. |
| `cws` | Workload security. The application then also needs the `SYS_PTRACE` capability and `/cws-instrumentation-volume/cws-instrumentation` in front of its command: see Datadog's docs. |
| `secrets`, `parameters` | More secrets and parameters for the Agent. |
| `ecs_task_definition_arn` | Leave it out. It should limit the rights on tasks, but AWS wants the ARN of a task there. See mistake 8. |
| `runtime_platform` | Set it for Windows: logs and workload security only work on Linux. |
| `agent_health_check`, `agent_cluster_name`, `agent_docker_labels`, `agent_linux_parameters`, `agent_readonly_root_filesystem`, `container_mount_path_prefix`, `enable_cloud_network_monitoring` | Details of the Agent. |

## Outputs

The example uses the ones that every service needs. The others:

| Output | For |
|---|---|
| `datadog_agent_container`, `datadog_log_router_container`, `datadog_cws_container` | The containers separately, each as a list. |
| `datadog_containers_json` | All of them as one JSON string. |
| `dd_api_key_secret_arn`, `dd_api_key_kms_key_id` | The API key's secret and the KMS key you passed. |
| `parsers_config_s3_key`, `filters_config_s3_key` | Where the log rules are in the bucket. |
| `pull_cache_prefixes`, `pull_cache_rule_urls`, `pull_cache_rule_arns` | The pull-through cache rules in use. |
| `context` | The label's context, for other modules. |

## Your own log rules

For PHP, Nginx, Envoy, .NET, Node.js and Datadog's own log lines, start from the presets
module, `registry.connectstudios.com/luscii/luscii-presets/fluentbit`. Its two outputs
fit here:

```hcl
  s3_config_bucket = {
    name       = var.fluentbit_config_bucket
    kms_key_id = var.fluentbit_config_kms_key_id # only if the bucket uses a KMS key
  }
  log_config_file_format = "conf"
  log_config_parsers     = module.presets.log_config_parsers
  log_config_filters     = module.presets.log_config_filters
```

- **Use `conf`.** The default is `yaml`, but there the module writes the fields that a
  `modify` filter adds in a form that Fluent Bit doesn't know.
- **Filters without any parser are not loaded.** The module uploads them, but the router
  never reads them. Give at least one parser.
- **`match` follows the container's name:** `app-firelens-*` for a container called
  `app`, and `*` for all. Patterns such as `docker.*`, as in the README, match nothing.
- **Parsers run first, then the filters, in order.** A parser with a `filter` removes the
  field it reads (`log`), unless `preserve_key` is true. A later filter on `log` then
  doesn't see that line any more, so filter on a parsed field instead.
- **A parser without a `filter` is only defined, never applied.**
- **A `grep` filter with `regex` keeps only lines that match.** Lines without that field
  are dropped as well. `exclude` keeps them.

## Mistakes to look for

1. **`site` is set, but `host_endpoint` isn't.** Metrics and traces then go to the EU, but
   the logs go to Datadog's US site, where the key isn't valid.
2. **The API key as `value`.** It ends up in Terraform's state. Prefer `value_from_arn`.
3. **One of the two policies is missing.** Without the first, the task doesn't start.
   Without the second, the router can't read its rules in S3.
4. **`agent_readonly_root_filesystem = true` without extra volumes.**
   `task_definition_volumes` doesn't list `agent-config`, `agent-tmp` and `agent-run`, but
   the Agent does mount them. Add those three to the task definition yourself.
5. **A memory limit for the log router.** `fluentbit_config.memory_limit_mib` has no
   effect, because the module writes it under a name that ECS doesn't know.
6. **The application waits for a healthy Agent,** through `container_depends_on`, even
   though the Agent isn't essential. If the Agent can't start, neither does the
   application. Leave that entry out if the service must start without Datadog.
7. **Datadog switched off with `count`, but its outputs still used.** Without the log
   configuration the container logs nowhere: fall back to `awslogs`.
8. **The Agent must read tasks through the ECS API.** `task_role_policy_json` doesn't
   allow that: its rights on tasks are for the cluster's ARN with `/*`, which matches no
   task. Add your own statement for `arn:aws:ecs:<region>:<account>:task/<cluster>/*`.
