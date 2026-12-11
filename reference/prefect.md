# Prefect CLI & VM Management Cheatsheet

A command-line reference for monitoring flow runs, inspecting logs, managing deployments, and troubleshooting a Prefect instance on a remote VM when the Web UI is unavailable.

---

## 1. Environment & Connection Check

Verify that your CLI is pointing to the correct Prefect API (self-hosted server or Prefect Cloud) before running management commands.

```bash
# View active profile and PREFECT_API_URL
prefect config view

# List available configuration profiles and switch if needed
prefect profile ls
prefect profile use <PROFILE-NAME>

# Check Prefect version and environment details
prefect version
```

---

## 2. Monitoring Flow Runs & Logs

Use `prefect flow-run` commands to find runs and retrieve their logs directly in the terminal.

### Find Flow Run IDs
```bash
# List the 15 most recent flow runs
prefect flow-run ls

# Filter by state (FAILED, RUNNING, COMPLETED, SCHEDULED, CRASHED)
prefect flow-run ls --state-type FAILED

# Filter by specific flow name and limit output
prefect flow-run ls --flow-name "my-flow-name" --limit 10
```

### View & Export Logs
```bash
# Print all logs for a specific flow run
prefect flow-run logs <FLOW-RUN-ID>

# View the last 20 log lines (or specify a custom count with -n)
prefect flow-run logs <FLOW-RUN-ID> --tail
prefect flow-run logs <FLOW-RUN-ID> --tail -n 50

# Export logs to a local file for searching with grep/less
prefect flow-run logs <FLOW-RUN-ID> > flow_run.log
```

### Inspect & Control Runs
```bash
# View full run metadata, parameters, and state error messages
prefect flow-run inspect <FLOW-RUN-ID>

# Stream live status updates for an active run until completion
prefect flow-run watch <FLOW-RUN-ID>

# Cancel an active or stuck flow run
prefect flow-run cancel <FLOW-RUN-ID>

# Delete a flow run record
prefect flow-run delete <FLOW-RUN-ID>
```

---

## 3. Deployments & Scheduling

Trigger, pause, or inspect scheduled deployments without the UI.

```bash
# List all deployments
prefect deployment ls

# Inspect deployment configuration, parameters, and schedule
prefect deployment inspect "<FLOW-NAME>/<DEPLOYMENT-NAME>"

# Trigger an immediate ad-hoc run of a deployment
prefect deployment run "<FLOW-NAME>/<DEPLOYMENT-NAME>"

# Trigger a run with custom JSON parameters
prefect deployment run "<FLOW-NAME>/<DEPLOYMENT-NAME>" --param key="value"

# Pause or resume a deployment's automatic schedule
prefect deployment schedule pause "<FLOW-NAME>/<DEPLOYMENT-NAME>"
prefect deployment schedule resume "<FLOW-NAME>/<DEPLOYMENT-NAME>"
```

---

## 4. Work Pools & Workers

Verify that your infrastructure queues are healthy and actively polling for scheduled work.

```bash
# List all work pools and their status (READY, NOT_READY, PAUSED)
prefect work-pool ls

# Inspect a specific work pool and its active workers
prefect work-pool inspect "<POOL-NAME>"

# Pause or resume a work pool
prefect work-pool pause "<POOL-NAME>"
prefect work-pool resume "<POOL-NAME>"

# Start a worker process manually on the VM
prefect worker start --pool "<POOL-NAME>"
```

---

## 5. Blocks, Variables & Concurrency Limits

Manage runtime configuration, credentials, and execution throttling from the CLI.

```bash
# List registered block types and saved block documents
prefect block type ls
prefect block ls

# Manage Prefect variables
prefect variable ls
prefect variable set <VAR-NAME> "<VALUE>"
prefect variable get <VAR-NAME>
prefect variable delete <VAR-NAME>

# Manage task tag concurrency limits
prefect concurrency-limit ls
prefect concurrency-limit create <TAG-NAME> <MAX-SLOTS>
prefect concurrency-limit inspect <TAG-NAME>
prefect concurrency-limit delete <TAG-NAME>
```

---

## 6. VM Troubleshooting (When the Server or UI Is Down)

If CLI commands return a `Connection refused` or API timeout error, the self-hosted Prefect server process itself may be down on the VM.

### Check Server & Worker System Services
Depending on how Prefect is daemonized on your VM, inspect the host logs directly:

* **Systemd services:**
  ```bash
  # Check service status
  sudo systemctl status prefect-server
  sudo systemctl status prefect-worker

  # Tail live system logs
  journalctl -u prefect-server -n 100 -f
  journalctl -u prefect-worker -n 100 -f

  # Restart services
  sudo systemctl restart prefect-server
  sudo systemctl restart prefect-worker
  ```

* **Docker / Docker Compose:**
  ```bash
  # Check running containers
  docker ps -a

  # View container logs
  docker logs --tail 100 -f <prefect-server-container>
  docker logs --tail 100 -f <prefect-worker-container>
  ```

### Verify Server Port & Database Health
```bash
# Check if Prefect server is listening on the default port (4200)
ss -tulpn | grep 4200

# Hit the API healthcheck endpoint directly
curl -i [http://127.0.0.1:4200/api/health](http://127.0.0.1:4200/api/health)

# Start the server manually in the foreground for debugging
prefect server start --host 0.0.0.0
```
