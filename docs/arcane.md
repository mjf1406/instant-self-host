# InstantDB on Arcane

Use this page to run the same stack on [Arcane](https://getarcane.app/) that the [README](../README.md) deploys with Portainer. The Compose file, Cloudflare Tunnel, Google OAuth, and backup steps stay the same. Only the deploy UI changes.

Arcane deploys this repo through a **Pull** Git Sync. Turn **Sync Files** on so Arcane copies `backup/` as well as `docker-compose.yml`. The `backup` image is built from that folder. It is not on Docker Hub.

Object storage uses `pgsty/silo` and `pgsty/mc`. The Compose service name stays `minio`, so the tunnel still points at `http://minio:9000`. Existing `minio_data` volumes keep working.

## What you need

- Ubuntu server with Docker and Arcane already running
- The same Cloudflare, Google, and R2 prerequisites as [README section 1](../README.md#1-prerequisites)
- This repository added in Arcane under **Git Syncs → Git Repositories**

Complete [README sections 2 and 3](../README.md#2-create-the-cloudflare-tunnel) first: create the tunnel, add the three hostnames, and create the Google OAuth client.

## 1. New install

1. In Arcane, open **Projects**, then the dropdown next to **Create Project**, and choose **From Git Repo**.
2. Choose **Pull**. Set **Sync Name** to the project name you want, for example `instantdb`.
3. Leave **Target Type** as **Project**.
4. Pick this Git repository and branch `main`.
5. Set **Compose File Path** to `docker-compose.yml`.
6. Turn **Sync Files** on. Leave **Auto Sync** off. Leave **Pull Image After Sync** off unless you want Instant's `latest` images refreshed on every sync.
7. Open **Environment Variables**. Paste the contents of [`.env.example`](../.env.example). Replace the same values listed in [README section 4](../README.md#4-deploy-in-portainer).
8. Set `BACKUP_HEALTH_ALLOW_UNINITIALIZED=yes`. Arcane waits for every container to become healthy. Before the restic repository exists, `backup` would otherwise stay unhealthy and the first deploy would fail.
9. Leave `RESTIC_INIT_CONFIRM`, `RESTORE_*`, and `INSTANT_PLATFORM_TOKEN` empty.
10. Click **Add Sync**, then **Build & Deploy**.

`createbuckets` is a one-shot job. It is normal for that container to exit after it creates the MinIO buckets.

If the deploy log says the Dockerfile or build context is missing, **Sync Files** was off. Turn it on, sync again, and redeploy.

If Arcane reports `pull access denied` for the backup image, the project did not build `backup/Dockerfile`. Confirm **Sync Files** copied `backup/`, then use **Build & Deploy**.

## 2. Verify and lock down

Follow [README sections 5 and 6](../README.md#5-verify). A healthy backend returns `{"wal":"ok"}`. Sign in to the dashboard, then close sign-ups.

## 3. First-time backups

Use [README section 9](../README.md#9-backups). Put R2 values in the Arcane project's environment variables instead of Portainer. After you change a variable, **Redeploy** so the backup container sees it.

Find the backup container on the Ubuntu host:

```sh
sudo docker ps -a --filter name=backup
```

On a typical Arcane project named `instantdb` it looks like `instantdb-backup-1`. Use the **NAMES** column as `CONTAINER_NAME` in the README commands.

Initialize the repository, run the first snapshot, and run the restore drill with the same `docker exec` commands as the README.

After the first successful backup, clear `BACKUP_HEALTH_ALLOW_UNINITIALIZED` and redeploy. From then on the healthcheck should fail if snapshots stop.

## 4. Update

1. Open the Git-synced project.
2. Click **Sync from Git**.
3. Click **Redeploy**. Instant publishes new `server` and `dashboard` images on `latest`. Redeploy rebuilds the `backup` image from this repo.

Leave Arcane auto-update and Auto Sync off for this project. A surprise recreate of Postgres or MinIO is harder to undo than a manual update.

The Compose file is read-only on a Pull sync. Change it in Git, then sync. `.env` values stay editable in Arcane.

## 5. Move a live Portainer instance

Docker names volumes from the Compose project name. If Arcane uses a different name, Instant starts with an empty database.

Do this only after a throwaway Arcane deploy of this stack has succeeded. Give that test its own tunnel token and R2 bucket. Reusing the production tunnel token would send live traffic to the test stack.

1. Take a fresh backup and pass the restore drill. See [README section 9](../README.md#9-backups).
2. Copy every Portainer environment variable exactly, including `POSTGRES_PASSWORD`, `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD`, and `RESTIC_PASSWORD`. A new Postgres password will not open the existing volume.
3. Record the Compose project name and the four volumes:

   ```sh
   sudo docker inspect CONTAINER_NAME --format '{{ index .Config.Labels "com.docker.compose.project" }}'
   sudo docker volume ls
   ```

   Use any Instant container from the running stack. The volumes are named `<project>_backend-db`, `<project>_minio_data`, `<project>_server_config`, and `<project>_backup_staging`, unless you set `BACKUP_STAGING_SOURCE` to a host path.

4. In Portainer, stop the stack. Turn off GitOps auto-update or the stack webhook. Do **not** delete the stack. Do **not** delete its volumes.
5. Confirm the Instant containers are stopped:

   ```sh
   sudo docker ps --filter name=postgres
   ```

   Two Postgres containers must never share `backend-db`.

6. Create the Arcane Pull sync with **exactly** the same project name you recorded in step 3. Turn **Sync Files** on. Paste the copied variables. Leave `BACKUP_HEALTH_ALLOW_UNINITIALIZED` empty if backups already succeed.
7. If Arcane appends a suffix such as `-1`, or rejects the name, stop. Do not deploy. A different name creates new empty volumes. Setting `COMPOSE_PROJECT_NAME` in `.env` does not override the name Arcane assigns.
8. **Build & Deploy**.
9. Confirm the new containers mounted the old volumes. The first Arcane deploy pulls `pgsty/silo` onto the existing `minio_data` volume:

   ```sh
   sudo docker inspect PROJECT-postgres-1 --format '{{ range .Mounts }}{{ .Name }} {{ .Destination }}{{ println }}{{ end }}'
   sudo docker inspect PROJECT-minio-1 --format '{{ range .Mounts }}{{ .Name }} {{ .Destination }}{{ println }}{{ end }}'
   ```

   You should see the four volume names from step 3. Then open the dashboard, confirm existing apps and files, and run one backup.

### Rollback

1. In Arcane, click **Down**. Keep the volumes and project files.
2. In Portainer, start the original stack.
3. Confirm `{"wal":"ok"}` and that the dashboard still shows the same apps.

Never use Arcane **Destroy** with volume removal. That deletes the live database.

## Notes

- Arcane **Redeploy** is the equivalent of Portainer **Pull and redeploy**.
- Arcane project environment variables are the equivalent of Portainer stack variables.
- After a live move, leave the stopped Portainer stack in place until you are sure Arcane is using the old volumes.
