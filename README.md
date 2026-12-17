# docker-cicd-lab

DevOps Lab Practical Assessment project demonstrating Git version control, branching and merging (`main` and `development`), Docker containerization, and GitHub Actions CI/CD.

## Project Files

- `index.html` — Sample HTML application page
- `server.js` — Node.js HTTP server serving `index.html` on port `3000` (and `/health` endpoint)
- `Dockerfile` — Container definition using `node:20-alpine`
- `.github/workflows/ci.yml` — GitHub Actions CI workflow triggered on every push

## Run Locally

```bash
node server.js
```

Open `http://localhost:3000` in a browser or test with `curl http://localhost:3000`.

## Run with Docker

```bash
docker build -t docker-cicd-demo .
docker run -d -p 3000:3000 --name devops-app docker-cicd-demo
curl http://localhost:3000
```
