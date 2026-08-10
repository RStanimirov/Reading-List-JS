# Reading List – JavaScript

A simple web application for managing a personal reading list, built with **Node.js, Express, MongoDB and Pug**.

The application allows users to add books to their reading list, mark books as read, and remove books from the list. Book data is stored in MongoDB using Mongoose.

This project was developed as part of the **SoftUni Containers and Cloud** course and demonstrates a Node.js application prepared for deployment in an Azure environment.

## Features

* Add books to the reading list
* Store the book title and author
* Display books that are still to be read
* Mark a book as read
* Record the date when a book was read
* Delete books from the list
* Persist application data in MongoDB
* Use Azure Key Vault to retrieve the database connection string
* Server-side rendering with Pug
* Responsive UI using Bootstrap

## Technologies

* **Node.js**
* **Express.js**
* **MongoDB**
* **Mongoose**
* **Pug**
* **Bootstrap 5**
* **Azure Key Vault**
* **Azure Identity**
* **dotenv**

The application uses Express as its web framework, Mongoose for MongoDB access, Pug as the view engine, and Bootstrap for styling.

## Application Structure

```text
Reading-List-JS/
│
├── bin/
│   └── www
│
├── config/
│   ├── connection.js
│   └── keyvault.js
│
├── models/
│   └── book.js
│
├── public/
│   └── stylesheets/
│
├── routes/
│   └── index.js
│
├── views/
│   └── *.pug
│
├── .env.sample
├── .gitignore
├── app.js
├── package.json
└── package-lock.json
```

## How It Works

The application connects to MongoDB when the Express application starts. The database connection is obtained through the configuration module. If `DATABASE_URL` is not already available as an environment variable, the application retrieves it from **Azure Key Vault**.

Azure authentication is implemented using `DefaultAzureCredential`, allowing the same application configuration to work with supported Azure authentication mechanisms in development and Azure-hosted environments.

The main application routes are:

| Method | Route         | Description              |
| ------ | ------------- | ------------------------ |
| GET    | `/`           | Display the reading list |
| POST   | `/addBook`    | Add a new book           |
| POST   | `/readBook`   | Mark a book as read      |
| POST   | `/deleteBook` | Delete a book            |

## Book Model

Books are stored using a Mongoose schema containing:

```text
bookName
author
read
readDate
```

The application separates books into two lists:

* **Books to Read**
* **Completed Books**

## Configuration

Create a `.env` file based on `.env.sample`:

```env
ENVIRONMENT=development
DATABASE_NAME=azure-books-app

DATABASE_URL=

KEY_VAULT_NAME=your-key-vault-name
KEY_VAULT_SECRET_NAME_DATABASE_URL=DATABASE-URL

AZURE_TENANT_ID=
AZURE_CLIENT_ID=
AZURE_CLIENT_SECRET=
```

For local development, `DATABASE_URL` can be supplied directly.

When using Azure Key Vault, the application expects the database connection string to be stored as a Key Vault secret and uses the Key Vault name and secret name supplied through environment variables.

> **Important:** Never commit `.env` files or Azure credentials to the repository.

## Installation

Clone the repository:

```bash
git clone https://github.com/RStanimirov/Reading-List-JS.git
cd Reading-List-JS
```

Install the dependencies:

```bash
npm install
```

Configure the required environment variables in `.env`.

Start the application:

```bash
npm start
```

The application runs on:

```text
http://localhost:3000
```

The default port is `3000`, although it can be overridden with the `PORT` environment variable.

## Azure Deployment

The project includes Azure-specific configuration for retrieving secrets from **Azure Key Vault**.

The application uses:

```text
@azure/identity
@azure/keyvault-secrets
```

and creates a `SecretClient` for the configured Key Vault. The database connection string is retrieved at runtime rather than being stored directly in the application source code.

This makes the project suitable for demonstrating:

* Azure App Service deployment
* Managed identity / Azure authentication
* Azure Key Vault
* Secure application configuration
* MongoDB connectivity
* Cloud application deployment

## Learning Objectives

This project provides practical experience with:

* Building a Node.js web application
* Creating Express routes
* Working with MongoDB and Mongoose
* Server-side rendering with Pug
* Managing environment variables
* Integrating Azure services
* Storing application secrets in Azure Key Vault
* Preparing a web application for cloud deployment

## Project Context

**Course:** SoftUni – Containers and Cloud
**Technology:** JavaScript / Node.js
**Application type:** Server-rendered web application
**Database:** MongoDB
**Cloud services:** Microsoft Azure Key Vault

## License

This project is intended for educational purposes.
