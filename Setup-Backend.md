The process for building and deploying the backend service is outlined on this page.

### Dependencies
* Gradle to build the service.
* Apache Tomcat to run the service on a separate server.

**Note:** Users wishing to test the service can simply install the Spring plugin for Eclipse and run it that way.

### Build
Build using [gradle](https://gradle.org/).

```bash
cd TreePLE-Spring/
gradle build
```

### Deploy
Run deployment script.

```bash
cd deployment/
bash deploy.sh
```

The backend service should now be running on port 8080.