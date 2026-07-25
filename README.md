# my-app

Minimal Express server that responds with a welcome message on port 3000.

## Run with Node

```bash
cd /home/devops/node-app
npm install
npm start
```

Then open http://localhost:3000

## Run with Docker

```bash
cd /home/devops/node-app
docker build -t my-app:1.0 .
docker run -d --name my-app -p 3000:3000 my-app:1.0
```

Then open http://localhost:3000

Useful follow-ups:

```bash
docker logs -f my-app
docker stop my-app && docker rm my-app
```
