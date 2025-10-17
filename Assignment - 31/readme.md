# Backend Assignment 4: Creating a One-to-One Relationship in Prisma

## Prisma Setup
- Install Prisma: `npm install @prisma/cli @prisma/client`
- Configure Prisma to connect to your database.

## Define User and Post Data Models
- Update `schema.prisma` with User and Post models including the one-to-one relationship.
- To retrieve all data related to a user and their posts using Prisma with a one-to-one relationship.

## Prisma Migrations
- Run Prisma migrations: `npx prisma migrate dev --name init`

## Testing the Relationship
- Use Prisma Client to create and fetch data demonstrating the one-to-one relationship.

## Submission Guidelines
- Submit source code including `schema.prisma`, application code, etc.
- Provide setup instructions and guide for testing the one-to-one relationship in README.md.
- Include screenshots or logs demonstrating successful interaction with the relationship.