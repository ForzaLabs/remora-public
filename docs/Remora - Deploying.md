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
| **Push** | `npx @forzalabs/remora deploy` uploads the project straight to `REMORA_WORKER_HOST` | immediately |
| **Pull** | host the archive on S3 or HTTP and point the worker's `REMORA_CONFIG_URI` at it | the worker reads it at startup, then checks it before every run |

### **Push: `npx @forzalabs/remora deploy`**

```bash
npx @forzalabs/remora deploy
```

`deploy` packages the project and uploads it to the worker at `REMORA_WORKER_HOST`, authenticated with your `REMORA_LICENCE_KEY`. Both are read from your environment or your `.env`. The worker loads the project as soon as the upload arrives. A project that fails to load is refused, with the reason in the response.

Any HTTP client can do the same upload: a `POST` to `/cli/v2/uploaddeployment` with the archive as the `remora_config` file of a multipart form and `Authorization: Bearer <licence key>`.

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

A CLI or worker older than that refuses to load the project, naming both versions and saying to upgrade, instead of failing on a field it does not know. On a worker only that project fails: the others keep running, and a deploy of it is refused, so the copy already loaded stays. Without `remora`, nothing is checked.

`npx @forzalabs/remora init` writes the installed version. `npx @forzalabs/remora migrate` adds the field, or raises it as far as the updates it applies need, never lower than it was. **Raise it by hand when the project starts using a feature of a newer release**, so a worker still on an older one refuses it up front.

---

## **Several Projects on One Worker**

One worker can serve any number of projects, each loaded, refreshed and removed on its own. **Every project needs its own `name` in `project.json`.** That name is what keeps them apart.

- **Deploying a project whose name the worker already has replaces that project.** This is how you update one.
- **Deploying a project with a new name adds it**, next to the ones already there.

### **With `npx @forzalabs/remora deploy`**

Nothing to configure: run `npx @forzalabs/remora deploy` from each project. Each one lands in its own folder on the worker, and deploying one never touches the others.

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
