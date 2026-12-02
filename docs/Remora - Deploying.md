# Remora - Deploying

## **Overview**

A Remora worker runs a project's consumers on a server: on a schedule, from a queue, or when called. It needs the project's configuration: the `remora` folder, packaged as a zip archive. This page covers building that archive, getting it onto a worker, and running several projects on one worker.

---

## **Packaging a Project**

```bash
npx @forzalabs/remora package             # writes ./<project>.zip, e.g. ./billing.zip
npx @forzalabs/remora package -o out.zip  # anywhere else
```

`package` compiles the project first and refuses to package one that does not compile. The archive holds the project's configuration, with `project.json` at its root.

The default name is the project's `name`, lower-cased, with every character outside `a-z` and `0-9` turned into `-`, so archives from different projects don't overwrite each other in one folder or bucket. **Beyond that, the file name doesn't matter.** A worker identifies a project by the `name` in `project.json`, not by the archive's file name or the place it is stored.

---

## **Testing Locally, Deploying the Same Project**

Keep one project for both: write each source and producer as it runs deployed, and put what differs
on your machine under `environments` (see **Remora - Sources** and **Remora - Producers**):

```json
{
  "name": "claims-inbox",
  "engine": "aws-s3",
  "authentication": { "method": "implicit", "region": "us-east-1", "bucket": "${CLAIMS_BUCKET}" },
  "environments": {
    "dev": { "engine": "local", "authentication": { "method": "implicit", "path": "./sample_data" } }
  }
}
```

| Where | `REMORA_ENV` | Loads |
| --- | --- | --- |
| your machine | `dev`, e.g. in the project's `.env` | the `dev` overrides, merged over each resource |
| the worker | unset | every resource as written, without its overrides |
| another worker | e.g. `staging` | the `staging` overrides, where a resource has them |

The archive from `npx @forzalabs/remora package` holds every environment, so the same archive deploys anywhere; the
worker's `REMORA_ENV` decides. `npx @forzalabs/remora compile` checks the base and every environment, so a mistake in
the deployed configuration fails on your machine too. Every run logs the environment it loaded.

---

## **Getting It onto a Worker**

There are two ways. A worker can use both at once.

| Way | How | When the change is live |
| --- | --- | --- |
| **Pull** | host the archive on S3 or HTTP and point the worker's `REMORA_CONFIG_URI` at it | the worker reads it at startup, then checks it before every run |
| **Mount** | put the project's `remora` folder on a volume under the worker's `REMORA_DATA_PATH` | the worker reads it at startup, then checks it before every run |

### **Pull: `REMORA_CONFIG_URI`**

Upload the archive somewhere the worker can read it, and set `REMORA_CONFIG_URI` on the worker:

| Where | `REMORA_CONFIG_URI` |
| --- | --- |
| S3 | `https://<bucket>.s3.<region>.amazonaws.com/<key>` — read with the worker's own AWS credentials, which need `s3:GetObject` on the object |
| an S3 folder | `https://<bucket>.s3.<region>.amazonaws.com/<prefix>/`, ending in `/`: every `.zip` under it is a project. See [A folder of projects](#a-folder-of-projects). |
| HTTP | any `http://` or `https://` URL the worker can `GET` |
| a folder on the worker | the path of the folder that contains `remora` |

An S3 archive is given by its **HTTPS URL**, not an `s3://` URI. The key can be anything, e.g. `https://my-bucket.s3.eu-west-1.amazonaws.com/configs/billing.zip`.

**To update a project, overwrite the archive at the same URL.** Before every run the worker asks whether the archive has changed (by its ETag) and reloads the project if it has. No restart is needed.

### **Mount: a folder under `REMORA_DATA_PATH`**

Unzip the archive into a `remora` folder, or copy the project's own, onto a volume the worker mounts, then set `REMORA_DATA_PATH` to the folder that contains it (`/app` by default):

| On the volume | Loaded |
| --- | --- |
| `<REMORA_DATA_PATH>/remora` | as the worker's one project, when `REMORA_CONFIG_URI` is not set |
| `<REMORA_DATA_PATH>/projects/<any-folder>/remora` | each as its own project, always, beside any `REMORA_CONFIG_URI` |

**To update a project, change its files in place.** Before every run the worker checks the folder and reloads the project if anything in it changed. A folder added under `projects/` is loaded the next time the worker starts.

---

## **The Remora Version a Project Needs**

`project.json` can name the lowest Remora version that runs the project:

```json
{
    "name": "billing",
    "version": "1.0.0",
    "remora": "3.3.0",
    "settings": { "SQL_MAX_QUERY_ROWS": 10000 }
}
```

A CLI or worker older than that refuses to load the project, naming both versions and saying to upgrade, instead of failing on a field it does not know. On a worker only that project fails: the others keep running, and an update of it is refused, so the copy already loaded stays. Without `remora`, nothing is checked.

`npx @forzalabs/remora init` writes the installed version. `npx @forzalabs/remora migrate` adds the field, or raises it as far as the updates it applies need, never lower than it was. **Raise it by hand when the project starts using a feature of a newer release**, so a worker still on an older one refuses it up front.

---

## **Several Projects on One Worker**

One worker can serve any number of projects, each loaded, refreshed and removed on its own. **Every project needs its own `name` in `project.json`.** That name is what keeps them apart.

- **Updating one project's archive or folder reloads that project alone.** The others keep running.
- **Two projects with the same `name` are refused**: the second one is not loaded.

### **With mounted folders**

Put each project in its own folder under `<REMORA_DATA_PATH>/projects/`, e.g. `projects/billing/remora` and `projects/claims/remora`. The folder names don't matter; each project's `name` does.

### **With `REMORA_CONFIG_URI`**

**Give each project its own archive at its own URL**, and list them all, comma-separated:

```bash
REMORA_CONFIG_URI=https://my-bucket.s3.eu-west-1.amazonaws.com/configs/billing.zip,https://my-bucket.s3.eu-west-1.amazonaws.com/configs/claims.zip,https://my-bucket.s3.eu-west-1.amazonaws.com/configs/members.zip
```

> **Three projects uploading to the same key replace each other.** The worker reads exactly one archive per URL: whichever project uploaded last is the only one loaded from it. Give each project its own key, as above.

A project that fails to load is reported in the worker's log and does not stop the others from loading. Two URLs whose archives carry the same project `name` are refused: the second one is not loaded.

### **A folder of projects**

Instead of listing every archive, point `REMORA_CONFIG_URI` at an S3 folder. **A URL ending in `/` is a folder**, and every `.zip` under it, at any depth, is loaded as a project:

```bash
REMORA_CONFIG_URI=https://my-bucket.s3.eu-west-1.amazonaws.com/configs/
```

Each project then uploads its own archive there (`npx @forzalabs/remora package` already names it after the project), and nothing on the worker changes when a project is added. A folder can be combined with single URLs in the same comma-separated list.

The worker lists the folder at startup and **again every minute**:

| In the folder | On the worker |
| --- | --- |
| a new `.zip` | loaded as a new project; its CRON and QUEUE triggers start |
| a `.zip` overwritten | the project reloads |
| a `.zip` deleted | the project is unloaded and its triggers stop |
| an archive that fails to load | reported in the log, retried once it is uploaded again |

If the folder can't be listed (a permissions or network error), nothing is loaded or unloaded until it can be. The worker's credentials need `s3:ListBucket` on the bucket as well as `s3:GetObject` on the archives.

### **What projects on one worker share, and what they don't**

| | |
| --- | --- |
| **Secrets** | A `${VAR}` reference reads `<PROJECT>__VAR` before `VAR`, so a prefixed variable is private to its project and a bare one is shared by all of them. See [Sources](Remora%20-%20Sources.md#authentication-methods). |
| **Queues** | A QUEUE trigger's queue belongs to one project. See [Consumers](Remora%20-%20Consumers.md). |
| **Calling a consumer** | Once a worker holds more than one project, a request that runs a consumer must name its `project`. A worker with a single project needs no name. |
| **Capacity** | All projects share the worker's threads and memory. |

### **Removing a project**

`POST /admin/v2/removeproject` with `{ "project": "<name>" }` and an admin token unloads the project and deletes its folder. If the project is still listed in `REMORA_CONFIG_URI`, it comes back the next time the worker starts. Take it out of the list too. A project in an S3 folder is removed by deleting its archive from the folder.

---

## **Naming Your Workers**

`npx @forzalabs/remora worker` finds a worker on ECS by itself (see **Finding a worker** below), so naming it is
optional. `project.json` can list the workers a project is deployed to, by name, to pin where `worker` reads their
health, runs and logs. The block is shared with the team through the project:

```json
{
    "name": "billing",
    "version": "1.0.0",
    "settings": { "SQL_MAX_QUERY_ROWS": 10000 },
    "workers": {
        "prod": {
            "type": "aws-ecs",
            "region": "eu-west-1",
            "cluster": "remora",
            "service": "remora-worker",
            "logGroup": "/ecs/remora-worker",
            "profile": "prod-readonly"
        }
    }
}
```

| Field | |
| --- | --- |
| `type` | Where the worker runs. `aws-ecs` is the only type today. |
| `region` | AWS region of the cluster and the log group. |
| `cluster` | Name or ARN of the ECS cluster. |
| `service` | Name of the ECS service that runs the worker. |
| `logGroup` | CloudWatch log group the worker's tasks write to. |
| `profile` | Optional. AWS profile to read with, e.g. an SSO profile. Unset, your default AWS credentials are used. |

The command never connects to the worker: it reads with **your own AWS credentials**, so nothing on the worker is
opened and every read shows in CloudTrail under your name. No licence key is involved.

**Which target a call reads:** `--target <name>`, else the target named like `REMORA_ENV`, else the only one.
With several targets and none of those, the command stops and lists them. Flags override any field for one call:
`--region`, `--cluster`, `--service`, `--log-group`, `--profile`. Without a `workers` block, the four required
flags describe a target on their own. `npx @forzalabs/remora compile` checks the block like the rest of `project.json`.

### **Finding a worker**

With no `workers` block and not all four flags, the command looks for the worker in the AWS account your credentials
point at, in the region your profile resolves to (`AWS_REGION` or the profile's config; `--region` picks another):

- A worker is an ECS service whose task definition has an environment variable or secret named `REMORA_*` (every
  worker has `REMORA_LICENCE_KEY`). Its log group is that container's `awslogs-group`; without one, pass `--log-group`.
- Any of `--cluster`, `--service`, `--profile` given narrows the search.
- One found: on a terminal you confirm it before it is read. Several: on a terminal you pick one; with `--json` or
  off a terminal the command stops and lists them, so pick with `--service` (and `--cluster`).
- None found: the command says which region and how many clusters and services it searched.

Nothing is stored: the search runs on every call. Only one region is searched.

---

## **Monitoring a Worker**

`npx @forzalabs/remora worker status` shows how a worker deployed on ECS is doing, read from what it already writes:

- **Per task:** when it last sent a heartbeat, its Remora version, uptime and memory. A task is flagged **STALE** when
  its newest heartbeat is older than 2.5 times its interval (`REMORA_STATE_INTERVAL_MS`, 5 minutes by default).
- **From ECS:** tasks running against desired, each task's health, and why the last task stopped.
- **From the newest heartbeat:** the projects loaded and any that failed, CRON jobs, queues, capacity and runs in progress.

```bash
npx @forzalabs/remora worker status --target prod
npx @forzalabs/remora worker status --json
```

`--json` writes one `{"type":"worker:status",...}` line with the whole report, for a script to check. The target is
picked as in **Naming Your Workers**. The worker must write its logs to the log group with the `awslogs` driver, one
stream per task, and keep `REMORA_STATE_ENABLED` on (the default on a worker).

### **Control panel**

On a terminal, `npx @forzalabs/remora worker` opens a full-screen panel that keeps every worker up to date. Off a
terminal, in CI or with `--json` it prints `worker status` instead, so scripts read what they always did.

```bash
npx @forzalabs/remora worker
npx @forzalabs/remora worker --target prod --idle-minutes 5
```

- **Fleet** lists every worker: the ones in project.json's `workers` block, and any other a scan of your profile's
  region finds (see **Finding a worker**; the target flags narrow the scan). Each row shows tasks running against
  desired, heartbeat age, version, and runs and failures in the last hour; a worker that is down, failing or stale is
  flagged. Enter opens one; `--target <name>` opens that one straight away, and Esc goes back to the fleet.
- **Overview** shows the deployment and each task's heartbeat, version, uptime and memory; pick a task to see its
  threads and memory against its limit, its projects, runs in progress, cron and queues.
- **Runs** lists the runs in progress and those that finished in the last 24h (`t` switches to 7 days, `f` keeps the
  failed ones). Enter opens a run: its counts, timings, error, and only the log lines that name it.
- **Logs** follows the worker's raw log lines from the last 15 minutes on. Scroll up to pause, End to follow again;
  `l` filters by level, `/` searches, `a` keeps one task's lines.
- **Trends** draws runs, failures, failure rate, duration and memory over 24h or 7 days, with a row per consumer.
- **Ops** shows the CRON jobs and when each fires next, the waiting and dead-lettered messages on every queue the
  worker polls, the service's deployments and events, and why its tasks stopped.

Switch tabs with 1 to 5 or Tab; `?` lists every key. Only the tab on screen is read, every 5 to 60 seconds, and
7 days of history only when you ask for them. A read that fails, such as a missing permission, shows on the tab that
needed it and the panel stays open. The panel reads with the policy in **The IAM policy** below.

#### **Actions**

The panel can change a worker in three ways, each from the tab it applies to:

| Key | On | What it does |
| --- | --- | --- |
| `d` | Overview | Redeploys the service: a new ECS deployment with the task definition it runs now. The old tasks stop once the new ones are up |
| `x` | Overview | Stops the task selected. ECS starts a replacement; with one task, the worker runs none until it is up |
| `n` | Runs | Runs a consumer now, by sending `{"consumer": "<name>"}` to its project's `API_QUEUE`. It offers the consumers the worker has run or schedules, and those of the project in the current folder when the worker loads it; you can also type a name, as `project/consumer` when several projects on the worker take runs |

Each action opens a dialog that says exactly what will happen and who you act as. Nothing is sent until you type
the service's name (the consumer's for a run) and press Enter; Esc cancels. A run sends no run options: for filters
or a limit, use the execute-consumer API. An action that cannot be taken, such as a run on a worker whose projects
have no `API_QUEUE`, shows why instead. A run still under way on a task that stops is recorded as interrupted.

The dialog also asks for an optional reason. Stopping a task makes it the stop reason ECS shows. A run carries your
AWS identity and the reason as message attributes, and the worker writes them into the run's record, with the sender
SQS verified. Every action's identity, reason and outcome is also written to `remora/.temp/logs/remora.log` under the
folder the panel runs from, and CloudTrail records every call under your identity. Leave patient data out of the reason.

The result shows in place on the tab, and the views it changed are read again: a redeploy's rollout appears on Ops,
a run on Runs once a task picks it up. A missing permission shows as the action to grant, e.g.
`Missing AWS permission ecs:UpdateService`. Actions need the separate policy in **The write policy** below.

#### **Screen hygiene**

Because log lines and errors can hold patient data:

- The panel draws on the terminal's alternate screen: once you quit (`q` or Ctrl-C), nothing it showed is left in
  scrollback.
- After 15 idle minutes it locks: reading pauses and nothing read is shown until a key is pressed. `--idle-minutes`
  changes the time.
- `e` exports a snapshot of the open worker to `remora-worker-<name>-<time>.json`, in the current folder or
  `--export-dir`, readable only by you and never overwriting a file. It holds health and run metadata only: no log
  lines, no error text, no project load errors. Log lines and error text are a separate choice behind a warning;
  that file ends in `-with-logs` and may contain patient data.

### **Runs and logs**

`worker runs` lists the runs that finished, newest first, with the consumer, status, duration, rows read and written,
and the error. `worker logs` prints the worker's raw log lines.

```bash
npx @forzalabs/remora worker runs --since 7d --failed
npx @forzalabs/remora worker runs --consumer c_daily_output
npx @forzalabs/remora worker logs --since 30m --level warn
npx @forzalabs/remora worker logs --follow
```

- `--since` takes a number and a unit (`30m`, `24h`, `7d`); `runs` defaults to `24h`, `logs` to `1h`.
- `--failed` keeps runs that failed; `--consumer` keeps one consumer's runs.
- `--level` keeps JSON log lines at that level or above (`debug`, `info`, `warn`, `error`); lines that are not JSON log
  records always show.
- `--follow` polls every few seconds until Ctrl-C and shows each line once.
- `--json` writes one `{"type":"worker:runs",...}` line for `runs`, and one `{"type":"worker:log",...}` line per log
  line for `logs`.

Both read the same log group with the same `logs:FilterLogEvents` permission as `status`. `logs` shows every line the
worker wrote, so access to it is whatever your IAM grants on the log group.

### **The IAM policy**

Reading a worker needs only this policy, with your own AWS credentials, scoped to one log group and one service.
Replace the region, account id, cluster, service and log group:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "RemoraWorkerLogs",
            "Effect": "Allow",
            "Action": ["logs:FilterLogEvents"],
            "Resource": "arn:aws:logs:eu-west-1:123456789012:log-group:/ecs/remora-worker:*"
        },
        {
            "Sid": "RemoraWorkerService",
            "Effect": "Allow",
            "Action": ["ecs:DescribeServices"],
            "Resource": "arn:aws:ecs:eu-west-1:123456789012:service/remora/remora-worker"
        },
        {
            "Sid": "RemoraWorkerTasks",
            "Effect": "Allow",
            "Action": ["ecs:ListTasks"],
            "Resource": "*",
            "Condition": { "ArnEquals": { "ecs:cluster": "arn:aws:ecs:eu-west-1:123456789012:cluster/remora" } }
        },
        {
            "Sid": "RemoraWorkerTaskState",
            "Effect": "Allow",
            "Action": ["ecs:DescribeTasks"],
            "Resource": "arn:aws:ecs:eu-west-1:123456789012:task/remora/*"
        },
        {
            "Sid": "RemoraWorkerDiscovery",
            "Effect": "Allow",
            "Action": ["ecs:ListClusters", "ecs:ListServices", "ecs:DescribeTaskDefinition"],
            "Resource": "*"
        },
        {
            "Sid": "RemoraWorkerQueues",
            "Effect": "Allow",
            "Action": ["sqs:GetQueueUrl", "sqs:GetQueueAttributes"],
            "Resource": "arn:aws:sqs:eu-west-1:123456789012:*"
        }
    ]
}
```

The `RemoraWorkerQueues` statement lets the command show how many messages wait on each queue the worker polls,
and on its dead-letter queue; narrow the resource to those queues' names. The service's rollouts and events, and the
tasks it stopped recently, are read with the `ecs:DescribeServices`, `ecs:ListTasks` and `ecs:DescribeTasks` already
granted. None of these statements lets anyone change the worker.

The `RemoraWorkerDiscovery` statement is only needed to find a worker without a `workers` block or flags. Of a task
definition, finding one keeps only the names of its variables and secrets and its log group: values are dropped as
soon as they are read, and never shown, logged or saved. Finding one also describes every service it searches, so widen `RemoraWorkerService`'s resource to
`arn:aws:ecs:eu-west-1:123456789012:service/*`, or narrow the search with `--cluster` and `--service`.

A missing permission stops the command with the action to grant, e.g. `Missing AWS permission ecs:DescribeTasks`.

### **The write policy**

The panel's actions change the worker, so they need a policy of their own: grant it only to the people who may
redeploy, stop tasks or start runs. A user with the read policy alone sees each action fail with the permission it
lacks, and the panel stays open. Replace the region, account id, cluster, service and API queue name:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "RemoraWorkerRedeploy",
            "Effect": "Allow",
            "Action": ["ecs:UpdateService"],
            "Resource": "arn:aws:ecs:eu-west-1:123456789012:service/remora/remora-worker"
        },
        {
            "Sid": "RemoraWorkerStopTask",
            "Effect": "Allow",
            "Action": ["ecs:StopTask"],
            "Resource": "arn:aws:ecs:eu-west-1:123456789012:task/remora/*"
        },
        {
            "Sid": "RemoraWorkerRunConsumer",
            "Effect": "Allow",
            "Action": ["sqs:GetQueueUrl", "sqs:SendMessage"],
            "Resource": "arn:aws:sqs:eu-west-1:123456789012:remora-execute-consumer"
        }
    ]
}
```

Each statement enables one action, so leave out the ones a role should not take. `RemoraWorkerRunConsumer` names
the queue the project's `API_QUEUE` source polls; a queue encrypted with a customer-managed KMS key also needs
`kms:GenerateDataKey` and `kms:Decrypt` on that key. Who you act as is read with `sts:GetCallerIdentity`, which needs
no permission.
