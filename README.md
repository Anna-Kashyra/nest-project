# Nest Practice Project

A collection of progressive NestJS exercises covering REST modules, DTO validation, PostgreSQL database integration, migrations, authentication, pagination, and Swagger documentation.

## Branches

| Branch | Focus |
|---|---|
| `master` | Base NestJS application starter |
| `homework1` | User and post modules, entities, DTOs, and public/private response transformations |
| `homework2` | PostgreSQL and TypeORM integration, configuration, bcrypt registration, pagination, and CRUD modules |
| `homework3` | Database migrations and improvements to entity and API structure |
| `homework4` | QueryBuilder examples, TypeORM pagination, and entity relationships |

## Run the Project

```bash
npm install
npm run start:dev
```

For database branches (`homework2` onward), copy the environment template and configure PostgreSQL:

```bash
cp .env.example .env
```

Start the server with the environment variables defined in `.env`. In the most advanced branch, Swagger is available at `http://localhost:<APP_PORT>/api/docs`.

## Stack

NestJS, TypeScript, Express, TypeORM, PostgreSQL, class-validator, class-transformer, bcrypt, Swagger, Jest, ESLint, and Prettier.
