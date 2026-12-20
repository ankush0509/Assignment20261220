# One dashboard, two ticket queues

I deployed the [MultiEnv ticket application](https://github.com/ankush0509/Assignment20261220) on my Windows machine using Docker Compose. 

I created two tickets in each environment and closed one in each. The dashboard showed the right tickets on both pages. I then queried the Flask APIs from inside the frontend container to check the results independently of the browser.

## Added MongoDB_Data - Note: will not be uploaded in Production.

![React dashboard with development and production options](screenshots/Frontend_dashboard.png)

## Run it locally

After cloning this repository, open PowerShell in the folder containing [docker-compose.yml](docker-compose.yml). Check the [environment files](#environment-files) first if any are missing from your checkout.

```powershell
New-Item -ItemType Directory -Force -Path .\mongodb_data
docker compose config -q
docker compose up -d --build
docker compose ps -a
```
## How the requests reach Flask

The original React component had both backend addresses hardcoded. I changed [Tickets.js](frontend/src/pages/Tickets.js) to request a relative URL. That lets the browser use the same address it used to load the dashboard.

## There are three application images and one database container.

| Service | How it runs | Port on my machine |
|---|---|---|
| [frontend](frontend/Dockerfile) | Node 22 builds React. The final Nginx image contains the compiled site and proxy configuration. | 3000 → 80 |
| [dev](backend/dev/Dockerfile) | Python 3.12 runs Flask directly for development. | 3001 → 3001 |
| [prod](backend/prod/Dockerfile) | Gunicorn starts two workers and sends access and error logs to the container output. | 3002 → 3002 |
| mongo | MongoDB 7 stores both databases. Compose waits for the database ping before starting Flask. | Internal only, 27017 |

All four containers share the Compose bridge network. Docker resolves `dev`, `prod` and `mongo` by service name, so recreating a container doesn't require editing an IP address in the application. Nginx also serves `index.html` when a visitor refreshes `/dev` or `/prod`, allowing React Router to handle the page.

### Environment files

These are the values I used for the local deployment. If a file is missing, create it at the path shown.

| File | Contents |
|---|---|
| `.env` | `MONGO_DATA_PATH=./mongodb_data` |
| `backend/dev/.env` | `MONGO_URI=mongodb://mongo:27017/dev_db` |
| `backend/prod/.env` | `MONGO_URI=mongodb://mongo:27017/prod_db` |

The root file tells Compose where to store MongoDB files. Each backend reads its own connection string. Both applications use a collection named `todos`, so the database name in the URI determines which queue each one reads.

**Scope:** I used the local option for this assessment. All published ports bind to `127.0.0.1`. The production label identifies the Gunicorn environment in this exercise. Both databases share an unauthenticated MongoDB instance, and the development server has debugging enabled. Keep this setup local and use test data.

## How I tested the deployment

I added tickets through the Flask forms and checked the results in React. I deliberately completed different ticket numbers so that a routing mix-up would be easy to spot.

| Environment | Pending | Completed |
|---|---|---|
| Development | DEV-002 | DEV-001 |
| Production | PROD-2 | PROD-1 |

| Development | Production |
|---|---|
| ![Development ticket list](screenshots/DEV_URL.png) | ![Production ticket list](screenshots/Prod_URL.png) |

To check the connection between containers, I ran these commands from PowerShell. The two requests run inside the frontend container, where Docker can resolve the backend names.

```powershell
docker compose exec frontend wget -qO- http://dev:3001/api/tickets
docker compose exec frontend wget -qO- http://prod:3002/api/tickets
```

Each response contained the expected environment name and two tickets. To repeat the test with your own data, change one ticket's status, refresh both pages and compare the `completed` fields in the two responses.

### Where the data lives

I first used a Docker volume named `multienv_mongo_data`. I removed and recreated the containers, then checked that all four tickets were still there.

Later, I wanted the database files in the project folder. Before changing the mount, I used `mongodump` to back up both collections. The dump contained two documents from each database. I changed the mount to `./mongodb_data`, started MongoDB and verified that it created its WiredTiger files there.

**Changing the mount doesn't copy existing records.** The application started on the new path. I haven't verified a restore of the original four tickets into that folder. The table above records the test before the move.

To check the current mount and count tickets in each database, run the following commands.

```powershell
docker inspect multienv-mongo --format '{{range .Mounts}}{{println .Type .Source .Destination}}{{end}}'
docker compose exec mongo mongosh --quiet --eval "db.getSiblingDB('dev_db').todos.countDocuments({})"
docker compose exec mongo mongosh --quiet --eval "db.getSiblingDB('prod_db').todos.countDocuments({})"
```

For a repeatable persistence check, record the ticket titles and counts, run `docker compose down` followed by `docker compose up -d`, then compare the results after MongoDB is healthy. Keep the storage path unchanged during the test. The local database and backup folders are excluded from Git.

## The build error I ran into

Both Flask images built successfully on the first attempt. The frontend stopped at `npm run build` after npm had already installed the dependencies. The last line of the Docker output only reported exit code 1. The useful message was a few lines above it.

```text
[eslint] package.json » eslint-config-react-app/jest#overrides[0]:
Environment key "jest/globals" is unknown
```

I removed the Jest preset from the ESLint section of [frontend/package.json](frontend/package.json) and kept the standard React rules.

```diff
 "extends": [
-  "react-app",
-  "react-app/jest"
+  "react-app"
 ]
```

The next `docker compose up -d --build` completed successfully. This change leaves Jest-specific lint checks out of the build. If I add more frontend tests, I'll check the Jest and ESLint plugin versions before enabling that preset again.

### If something isn't working

| Symptom | First check |
|---|---|
| The frontend build fails | Run `docker compose --progress=plain build frontend` and look for the first compiler error. |
| Nginx returns 502 | Run `docker compose logs --tail=20 dev prod` and repeat the two internal requests above. If those work, check `docker compose exec frontend nginx -t`. |
| A page loads with no tickets | Compare the direct Flask JSON with the Nginx response. If both are empty, check the database URI and the active mount. |
| MongoDB won't start | Run `docker compose logs --tail=30 mongo`. Check folder permissions and file locking. Keep live database files outside cloud sync if it interferes with writes. |

## My test setup

I used Windows with WSL 2.7.3.0 and Docker Desktop. The Linux engine reported 8 CPUs and 7.645 GiB of memory. I ran Docker Engine 29.8.2 and Compose v5.6.0. No EC2 instance or AWS security group was involved.

On a fresh Windows machine, enable virtualization, run `wsl --install` in an administrator PowerShell window and restart if prompted. Install [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/) with the WSL 2 backend, start it in Linux container mode, then check that `docker version` shows both client and server. The first build needs internet access for images and packages.

## Deployment screenshots

The [screenshots folder](screenshots/) contains the full set. Expand a section below to inspect a particular part of the deployment.

<details>
<summary>Host and build</summary>

![Host and Docker versions](screenshots/Versions.png)

![Compose configuration and launch](screenshots/RunningYaml.png)

![Build result](screenshots/Build_Result.png)

![Docker images](screenshots/Docker_images.png)

![Docker Desktop](screenshots/Docker_desktop.png)

</details>

<details>
<summary>Container status and logs</summary>

![Container status overview](screenshots/Container%20Status.png)

![Container status detail](screenshots/ContainerStatus.png)

![Container health](screenshots/Container_Status_Health.png)

![Service logs](screenshots/Service_logs.png)

</details>

<details>
<summary>Flask ticket forms</summary>

![Development ticket form](screenshots/DEV_ticketing%20URL.png)

![Production ticket form](screenshots/PROD_ticketing%20URL.png)

</details>

<details>
<summary>Ticket operations</summary>

![Development ticket example](screenshots/ticketing2_dev.png)

![Production ticket example](screenshots/ticketing1_prod.png)

![Application test 1](screenshots/testing1.png)

![Application test 2](screenshots/testing2.png)

</details>

<details>
<summary>API responses and ticket status</summary>

![Development API](screenshots/API_tickets_dev.png)

![Production API](screenshots/Api_tickets_Prod.png)

![Development ticket status](screenshots/API_Ticket_status_Dev.png)

![Production ticket status](screenshots/Api_Ticket_Staus_prod.png)

</details>

<details>
<summary>Network and Nginx</summary>

![Container IP addresses](screenshots/NetworkIp_Check.png)

![Development request from frontend](screenshots/Checking_Frontend_container_Dev.png)

![Production request from frontend](screenshots/Checking_Frontend_container_prod.png)

![Nginx configuration check](screenshots/Nginx.png)

</details>

<details>
<summary>MongoDB and storage</summary>

![MongoDB environment configuration](screenshots/Mongo_ENV_Variables.png)

![MongoDB container](screenshots/MongoDb_container.png)

![MongoDB health check](screenshots/MondoDb_Health.png)

![MongoDB data directory](screenshots/mongoDB_Data.png)

![Container removal](screenshots/Docker_removing%20Containers.png)

![MongoDB directory migration](screenshots/Shifting%20mongoDB-Dir.png)

</details>

---

Deployment and testing by **Ankush Goel** · 20 December 2026
