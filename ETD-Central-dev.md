## Setup

- Ensure you are running Java 8.
- Ensure that you have Maven installed.
- Ensure that you have Docker installed and running.
- Clone the etdc-code repository to your machine.
- AWS credentials

Create the following files:

(etdc-code root)/etdc-wildfly/config

```
[profile default]
region = eu-west-2
```

(etdc-code root)/etdc-wildfly/credentials

```
[default]
aws_access_key_id =
aws_secret_access_key =
```

- Update Docker configs:

(etdc-code root)/etdc-wildfly/Dockerfile

```docker
FROM centos:7
# Set the WILDFLY_VERSION env variable
ENV WILDFLY_VERSION 14.0.1.Final
ENV WILDFLY_SHA1 757d89d86d01a9a3144f34243878393102d57384
ENV JBOSS_HOME /opt/jboss/wildfly

# User root user to install software
USER root

# Install packages necessary to run EAP
RUN yum update -y && yum -y install xmlstarlet saxon augeas bsdtar unzip java-1.8.0-openjdk-devel && yum clean all

# Create a user and group used to launch processes
# The user ID 1000 is the default for the first "regular" user on Fedora/RHEL,
# so there is a high chance that this ID will be equal to the current user
# making it easier to use volumes (no permission issues)
RUN groupadd -r jboss -g 1000 && useradd -u 1000 -r -g jboss -m -d /opt/jboss -s /sbin/nologin -c "JBoss user" jboss && \\
    chmod 755 /opt/jboss

# Set the working directory to jboss' user home directory
WORKDIR /opt/jboss

# Add the WildFly distribution to /opt, and make wildfly the owner of the extracted tar content
# Make sure the distribution is available from a well-known place
RUN cd $HOME \\
    && curl -O <https://download.jboss.org/wildfly/$WILDFLY_VERSION/wildfly-$WILDFLY_VERSION.tar.gz> \\
    && sha1sum wildfly-$WILDFLY_VERSION.tar.gz | grep $WILDFLY_SHA1 \\
    && tar xf wildfly-$WILDFLY_VERSION.tar.gz \\
    && mv $HOME/wildfly-$WILDFLY_VERSION $JBOSS_HOME \\
    && rm wildfly-$WILDFLY_VERSION.tar.gz \\
    && chown -R jboss:0 ${JBOSS_HOME} \\
    && chmod -R g+rw ${JBOSS_HOME}

# Ensure signals are forwarded to the JVM process correctly for graceful shutdown
ENV LAUNCH_JBOSS_IN_BACKGROUND true

# Switch back to jboss user
USER jboss

# Set the JAVA_HOME variable to make it clear where Java is located
ENV JAVA_HOME /usr/lib/jvm/java

# Expose the ports we're interested in
EXPOSE 8080
EXPOSE 8787
EXPOSE 9990

RUN mkdir /opt/jboss/.aws
COPY credentials /opt/jboss/.aws/credentials
COPY config /opt/jboss/.aws/config

COPY postgresql-42.2.5.jar $JBOSS_HOME/modules/org/postgres/main/postgresql-42.2.5.jar
COPY module.xml $JBOSS_HOME/modules/org/postgres/main/module.xml
COPY standalone.xml $JBOSS_HOME/standalone/configuration/standalone.xml

COPY run-default.sh $JBOSS_HOME/run-default.sh

RUN $JBOSS_HOME/bin/add-user.sh admin Password#123 --silent

# Set the default command to run on boot
CMD $JBOSS_HOME/run-default.sh

```

(etdc-code root)/docker-compose.yml

```yaml
version: '3'

services:

  etdc_db:
    image: postgres:10.4
    ports:
      - 5432:5432
    environment:
      POSTGRES_DB: etdc
      POSTGRES_USER: etdc
      POSTGRES_PASSWORD: password
    volumes:
     - ./etdc_db.sql:/docker-entrypoint-initdb.d/etdc_db.sql:ro

  etdc_wildfly:
    build: ./etdc-wildfly
    ports:
      - 8080:8080
      - 8787:8787
      - 9990:9990
```

- Launch the Docker containers:

```bash
$ (etdc-code root)/docker/docker-compose up
```

- If this is the first time you’ve started the DB, you’ll need to create your user. Run the following SQL queries (with your details):

```sql
INSERT INTO etdcUser(UserOID, UserEmail, UserName, UserStatusOID) VALUES(NEXTVAL('seq'), '[INSERT NAME]@agilebyte.co.uk', '[INSERT NAME]', 1);
INSERT INTO userproperty(useroid, propertyoid, propertyvalue) VALUES((SELECT useroid from etdcuser WHERE username='[INSERT NAME]'), (SELECT propertyoid FROM property WHERE propertyname='ETD Centre'), 'ETDC1');
INSERT INTO userrole(useroid, roleoid) VALUES((SELECT useroid from etdcuser WHERE username='[INSERT NAME]'), (SELECT roleoid FROM role WHERE rolename='Administrator'));
INSERT INTO userrole(useroid, roleoid) VALUES((SELECT useroid from etdcuser WHERE username='[INSERT NAME]'), (SELECT roleoid FROM role WHERE rolename='Manager'));
```

Replace *[INSERT NAME]* with your Cognito username

- Build frontend

```bash
$ npm install -g gulp-cli foundation-cli
$ cd etdc-frontend
$ foundation build
```

- Now, build and deploy the app. You can do this whenever you want.

```bash
$ (etd-code root)/deploy-local.sh [environment name - e.g. env1 or env2]
```