# Campus Notice Board

A simple Node.js HTTP API for displaying campus club notices.

## Features

- GET /health - Check application health.
- GET /notices - Retrieve all campus notices.

## Tech Stack

- Node.js 18+
- Native Node.js HTTP module
- Node.js built-in test runner

## Project Structure

src/       Application source code
tests/     Automated tests
docs/      Project documentation

## Prerequisites

- Node.js 18 or later
- npm

## Setup

Clone the repository:

git clone <repository-url>
cd <repository-folder>

No external dependencies are required.

## Environment Variables

Copy the example environment file:

cp .env.example .env

Configure the required values locally.

## Run

npm start

The application runs at:

http://localhost:3000

## API Endpoints

GET /health

Returns application health status.

GET /notices

Returns the available campus notices.

## Tests

Run:

npm test

## Documentation

See [Project Requirements](docs/PRD.md).
