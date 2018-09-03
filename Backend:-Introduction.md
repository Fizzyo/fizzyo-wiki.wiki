## What does "backend" stand for?

In the Fizzyo system, **backend** is an umbrella term that refers to everything that runs on the Fizzyo server, or, generally, on Azure. **Fizzyo server** is our own Ubuntu 16.04 server deployed as an [Azure Linux VM](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/overview).

At the moment, there are 3 major components:

1. **Fizzyo database**. This is a PostgreSQL 9.6 database that runs on [Azure Database SaaS](https://azure.microsoft.com/en-gb/services/postgresql/). The purpose of the database is to hold all of the data in the Fizzyo system.
2. **Fizzyo web API**. This is a Node.js web server that runs on the Fizzyo server. The purpose of the web API is to let external clients access and modify Fizzyo database, while providing an extra security layer (API uses various permission checks which are impossible to implement using the database alone). It is recommended that developers never modify the database directly, but rather use the relevant API endpoint.
3. **Fizzyo data validator**. This is a Node.js app that runs on the Fizzyo server. Its purpose is to run different scripts at fixed intervals, e.g. running a database diagnostic tool every midnight.

Check relevant pages in the sidebar for a detailed description of each component.

## Code and version control

All of the backend code is contained in a repository called `Fizzyo-backend`, which is accessible via this link: https://uclix.visualstudio.com/Fizzyo/_git/Fizzyo-backend (you must have the correct permissions to access it). This repository contains all of the relevant SQL database schemas, web API and data validator source code.

We make extensive use of Git, so it's crucial that you understand how Git works. Check out the Git section on [this page](https://foxypanda.me/useful-links/#git) to get started. An important aspect of using Git is writing good commit messages - please read [this article](https://chris.beams.io/posts/git-commit/) to learn what makes a good commit message.

## Production vs. staging instances

When developing a new feature, there is often a need to test something in a "toy" environment before letting real users access it. For this purpose, each of the components of Fizzyo backend exists as 2 separate instances: one in a **staging environment** and one in a **production environment**.

**Staging environment** is only used for development purposes, which means there's no risk of breaking any mission-critical services or accidentally deleting sensitive patient data. It is also available online (for example via [`https://api-staging.fizzyo-ucl.co.uk`](https://api-staging.fizzyo-ucl.co.uk/)), which makes it useful when you want to showcase a new feature to medical staff or other developers. Once a feature is proven to work correctly in a staging environment, it can be promoted to the **production environment**.

**Production environment** is used by real users, such as medical staff or Fizzyo patients. Due to this, any code that ends up in the production environment must first pass all of the tests. Otherwise, there's a risk of crashing critical services or corrupting sensitive data. Ideally, you should ask someone from the Fizzyo core development team to review your code before pushing it to production.

**Note:** Even though both staging and production backend instances are available online via the Fizzyo server, it is still recommended that you test new features locally. This way, you can be sure that you're the only one who's making changes to the environment, which makes it much easier (and quicker) to debug. See [this page](https://github.com/Fizzyo/fizzyo-wiki/wiki/Backend:-Setting-up-a-local-development-environment) for instructions on how to setup a local environment.