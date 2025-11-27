# Getting Started App

Node/Express to-do app containerized for Docker tutorials. Runs locally or in Docker; stores todos in SQL (SQLite by default, MySQL when configured).

## Highlights
- Dockerized runtime via `Dockerfile`.
- Deployed to an EC2 host with Docker installed and the container running on port 3000.
- Todos persist in SQL: SQLite on-disk fallback or MySQL when `MYSQL_*` env vars are provided.

## Local development
1. Install Node.js 18+ and Yarn.
2. Run `yarn install`.
3. Start the server with `yarn dev` for hot reload (nodemon) or `node src/index.js`.
4. Open http://localhost:3000. Data is saved to `/etc/todos/todo.db` when using the default SQLite mode.

## Run in Docker
Build and run the app image:
```
docker build -t getting-started-app .
```
SQLite (default) with a persistent volume:
```
docker run -d -p 3000:3000 -v todo-data:/etc/todos --name todos getting-started-app
```
MySQL-backed run (schema auto-creates on first start):
```
docker run -d -p 3000:3000 \
  -e MYSQL_HOST=your-mysql-host \
  -e MYSQL_USER=todoapp \
  -e MYSQL_PASSWORD=strongpassword \
  -e MYSQL_DB=todos \
  --name todos getting-started-app
```
Ensure the container can reach the MySQL host on port 3306.

## Deploy on EC2 with Docker
1. Install Docker (examples):
   - Amazon Linux: `sudo amazon-linux-extras install docker && sudo systemctl enable --now docker`
   - Ubuntu/Debian: `sudo apt-get update && sudo apt-get install -y docker.io && sudo systemctl enable --now docker`
2. Add your user to the docker group if desired: `sudo usermod -aG docker $USER` then re-login.
3. Bring the app to the instance: clone the repo or pull a published image.
4. Build or pull and run the container (choose SQLite volume or MySQL env vars from above).
5. Open the EC2 security group to port 3000 so the UI/API are reachable.

## SQL persistence
- SQLite: Default mode, stores `todo_items` in `/etc/todos/todo.db`.
- MySQL: Set `MYSQL_HOST`, `MYSQL_USER`, `MYSQL_PASSWORD`, and `MYSQL_DB` env vars (or point the matching `_FILE` vars at secret files). The app creates the `todo_items` table and converts `completed` flags automatically.

## Screenshots
![Docker on EC2](src/assets/docker-image-ec2.jpeg)
![Container view](src/assets/docker.jpeg)
