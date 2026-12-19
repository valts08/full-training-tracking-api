# full-training-tracking-api
This will be my main project that I use for learning Backend Engineering. I will update it multiple times a week to the best of my ability.

- Run npm install after cloning the repo.

- For building the Docker image, run the following command in the terminal:
// docker build -t training-tracker .
  - There's a basic Docker `compose.yaml` file too

- Run the Docker container using the following command:
// docker run --env-file .env -p 3000:3000 training-tracker

- Make sure your .env file includes the variables needed:
// PORT, DATABASE_URL and JWT_SECRET

- Look at the compose.yaml file as an example for a setup.

Link to live URL you can test the endpoints on - https://full-training-tracking-api-production.up.railway.app/

Services and their endpoints:
- Auth:
  - `/register` | POST
  - `/login` | POST
- Exercise:
  - `/` | GET
  - `/:id/update` | PUT
  - `/create` | POST
  - `/:id/delete` | DELETE
- User:
  - `/` | GET
  - `/admin/users` | GET
  - `/:id/update` | PUT
  - `/create` | POST
  - `/:id/delete` | DELETE
- Workout:
  - `/` | GET
  - `/:id` | GET
  - `/` | POST
  - `/:id/update` | PUT
  - `/:id/delete` | DELETE


To-dos:
- add try...catches for all routes reaching out to an external service (only Prisma for the time being)
