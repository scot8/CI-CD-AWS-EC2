# CI/CD to AWS EC2

Deploying a Node.js/Express app to an AWS EC2 server, in three parts.

| Part | Folder | What it covers |
|---|---|---|
| 1 | `part-1-nginx/` | Nginx configuration |
| 2 | `part-2-scripts/` | `deploy.sh` and `script-local.sh` deploy scripts |
| 3 | `part-3-ci-cd/` | GitHub Actions workflows (`cd-easy.yaml`, `cd-final.yaml`) |

## The app

`server/` is an Express app with a database module, an auth middleware and `admin` and `user` routes.

```bash
cd server
npm install
node index.js
```
