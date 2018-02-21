## Required Tools
If you want to run a copy of EmergentMUD locally from the public Docker image, you need to have [Docker](https://www.docker.com/products/docker) installed. Make sure that when you install Docker on your machine you also get [Docker Compose](https://docs.docker.com/compose/). In most cases the installer will install both tools for you at once.

EmergentMUD is a large, complex piece of software. These instructions assume that you are familiar with using the command line or terminal for typing commands in on your machine, that you have a working network connection, a programmer's text editor such as Atom, or Vim, a web browser, and that you are comfortable with installing software.

## Required Configuration
Make an empty directory somewhere on your computer, where you want the MUD's files to live. You'll need to create two new text files in that directory: `secrets.env` and `docker-compose.yaml`.

The first file is called `secrets.env`. The file should look like [secrets.env.sample](https://github.com/scionaltera/emergentmud/blob/master/secrets.env.sample) in the git repository except that you need to fill in all the missing values. To do that, you'll need to go to [Facebook](https://developers.facebook.com) and [Google](https://console.developers.google.com) to register your application and get their IDs and secrets for OAuth. The details of how to do this are out of scope for this document, but both sites have pretty good help for how to get started. Please remember that the OAuth secrets are *secret*, and should be treated as such. Don't share them with other people and don't check them into your version control.

The second file is called `docker-compose.yaml`. The file should look something like this:

```yaml
version: "2"
services:
  postgres:
    image: postgres:9.6
    ports:
     - "5432:5432"
    environment:
      POSTGRES_USER: emergentmud
      POSTGRES_PASSWORD: emergentmud
      POSTGRES_DB: emergentmud
  emergentmud:
    image: scionaltera/emergentmud:latest
    ports:
     - "8080:8080"
     - "5005:5005"
    links:
     - postgres
    env_file: secrets.env
```

This file tells Docker that you want a [PostgreSQL](https://www.postgresql.org/) instance and an EmergentMUD instance. It describes which ports to open on each, and how the networking should link together between them.

## Starting the Server
The command to get everything started is `docker-compose up`. You should see it download and extract all the Docker images, then the logs will scroll by as the services start up. When they're done booting, point your browser at http://localhost:8080 (or the IP for your docker VM if you're using boot2docker) and you should see the front page for EmergentMUD. If you have configured everything correctly for OAuth in Facebook and Google, you should be able to log in and play.