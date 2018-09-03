## Why do I need a local development environment?

> *Note:* VSTS stands for *[Visual Studio Team Services](https://visualstudio.microsoft.com/team-services/)*.

Since Fizzyo backend is a complex system, there are multiple non-trivial steps you have to follow to setup your own local backend instance. Some developers think that this initial effort is not worth it, and choose to use the online staging environment instead. This approach is not desirable, as it makes development less efficient in the long-term.

**What you lose if you only use the staging environment:**

* ❌ You have to wait for your code to be deployed every time you make a change. This means that even if you change a single letter in your code, you need to spent at least a minute to see your change in action. This is because you'll need to open the VSTS web portal to trigger a new deploy, and then wait 40 or more seconds for VSTS to build the source code, upload it to the server and wait for apps to be restarted.
* ❌ You never know if your data will be there tomorrow. Imagine you're testing a new feature and you added some dummy data to the staging database, just to play around with the implementation. Since safety of the staging database is not guaranteed, someone can delete all of your data or drop the whole database entirely.
* ❌ Your work can clash with the work done by someone else. If you're both trying to deploy a new feature to the staging environment at the same time and there's a bug in your code, trying to figure out whose code was the culprit becomes a nightmare.
* ❌ You develop bad Git commit habits. Since the only way to deploy code to the staging environment is by creating a new commit, many developers make one-line commits with rubbish titles like `Tweak code` or `Trigger deploy`. This is a bad practice since it makes it hard to figure out which commit changed what.

**What you gain if you setup a local development environment:**

* ✅ You can test your changes almost instantly. Since you're working locally, there is no need to push any code online. There's also no need to wait for *Visual Studio Team Services* to deploy your code to the Fizzyo server.
* ✅ Your local database is safe. Since your local database is hosted on your machine, you're the only one who can make changes to it, meaning you will never lose development data because someone else dropped the database.
* ✅ You are less likely interrupt someone else's work. Oftentimes the staging environment is used for demos and presentation to end users. You don't want to ruin someone's presentation by pushing broken code online because you couldn't test it locally.
* ✅ The Git commit log for `Fizzyo-backend` stays nice and clean. Since you can debug everything locally, you don't have to create any new commits until you're confident that the new feature works as expected. Once you're done, you can push the feature as a single commit (with [a descriptive commit message](https://chris.beams.io/posts/git-commit/)).

# Fizzyo backend deployment instructions

Instructions below should only be used to setup your own local development environment, do not use them for production/staging environments.

## 1. Installing Node.js

Install [Node.js v8.11.x](https://nodejs.org/en/). Node installation includes a package manager called [npm](https://www.npmjs.com/). Confirm you have the right versions by running the following commands:

```bash
$ node -v                                   
v8.11.4
$ npm -v
5.6.0
```

Make sure your Node version is `v8.11.x`. You might have to update npm using `npm install -g npm`, any 5.0+ version should work fine.

You could potentially use an older/newer version of Node to run the Fizzyo backend, but it's not recommended.

## 2. Fetching and building the source code

First of all, you need to get access to Fizzyo VSTS. If you can access [the `Fizzyo-backend` repo page](https://uclix.visualstudio.com/Fizzyo/_git/Fizzyo-backend), you already have the required permissions. Otherwise, contact Yun Fu, Kunal Kapoor or Tim Kuzhagaliyev so they can add you to our VSTS portal.

Then, choose a folder on your machine where you want to store the Fizzyo backend source code. Since there are multiple Fizzyo repositories, I suggest you create a folder called `fizzyo` and put all repositories inside it.

### Option 2A: Using SSH keys (recommended)

Follow [these instructions](https://docs.microsoft.com/en-gb/vsts/repos/git/use-ssh-keys-to-authenticate?view=vsts) to create an SSH key and add it to your account. Then clone the backend repository into the folder you chose:

```bash
$ cd fizzyo/
$ git clone uclix@vs-ssh.visualstudio.com:v3/uclix/Fizzyo/Fizzyo-backend
```

### Options 2B: Using HTTPS

This option is slightly more inconvenient since you'll have to type in your VSTS credentials every time you want to push something online. Either way, you can just clone the repository using HTTPS:

```bash
$ cd fizzyo/
$ git clone https://uclix.visualstudio.com/DefaultCollection/Fizzyo/_git/Fizzyo-backend
```

## 3. Setting up a local PostgreSQL database

See instructions on [this page](https://github.com/Fizzyo/fizzyo-wiki/wiki/Backend:-Create-a-local-PostgreSQL-database).

## 4. Running the web API and a data validator instance

## 5. Checking that everything works

## 6. Keeping your local backend instance up-to-date with online repository

## 7. Contributing to the source code