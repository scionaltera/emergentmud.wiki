## Required Tools
The code is built using the [Gradle wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html). The project structure follows the typical [Maven structure](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html) and is designed to be easy to set up locally for testing using Docker and Docker Compose. You will need the following tools installed and properly configured to run the site locally:

1. Java 8 or later.
1. Docker and Docker Compose.

## Required Configuration
The configurable settings for integrating with Facebook and Google are stored in a file called `secrets.env`. Because the project uses Spring Boot, the configuration can actually be provided in [many different ways](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html).

There is a sample of the secrets file included in the git repository which you can rename and fill out the information for your integrations. In order to get the API tokens you will need to register your application on the developer sites for [Facebook](https://developers.facebook.com) and [Google](https://console.developers.google.com).

Please remember that the OAuth secrets are *secret* and should be treated as such. Make sure not to check them in to your version control or share them with other people.

## Compiling the Project
To start up the site after you set up the env file, you just need to run `./gradlew clean buildDocker` from the command line. That will build the project, run the tests, and finally build the Docker image. To start everything up after it's done building, type `docker-compose up`.

## Running the Project
The first time you run `docker-compose up` will take some time because it needs to download the PostgreSQL container. After they are downloaded and unpacked, you should see the logs for all of the services starting up. Once everything has started up, point your browser at `http://localhost:8080` (or your docker VM if you're using boot2docker) and you should see the front page. If you have configured everything correctly in Facebook and Google, you should be able to log in and play.

## Developing New Code
If you want to run your own copy of EmergentMUD there are probably a thousand things you want to customize. Your best bet is going to be to fork the project on GitHub, write your new code and build your own Docker containers from your fork.

## Debugging
### Remote Debug with IDEA
The Docker image produced by the Gradle build is already set up to enable the remote debugging port on port 5005. I use IDEA for development, which makes it very easy to [set up a remote debug profile](http://stackoverflow.com/questions/21114066/attach-intellij-idea-debugger-to-a-running-java-process). Once you're attached, you can set breakpoints and inspect variables to your heart's content.

### PostgreSQL Statement Logging
If you need to make the PostgreSQL Docker image produce logs of all the SQL queries it executes, here's an easy way to do it. Run the following SQL statement.

```sql
ALTER ROLE emergentmud SET log_statement TO 'all';
```

Then reconnect all connections to the database. If you're using Docker Compose, that would be `Ctrl+C` then `docker-compose up` **without** doing `docker-compose down`. That will restart EmergentMUD without clearing the database first. The altered role will make all connections for user `emergentmud` log every statement they execute. When you restart the PostgreSQL container the setting will be removed and you'll have to do it again.