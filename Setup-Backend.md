The process for building and deploying the backend service is outlined on this page.

### Dependencies
* [Gradle](https://gradle.org/)
* [Apache Tomcat](tomcat.apache.org/)

**Note:** Users wishing to test the service can simply install the Spring plugin for Eclipse and run it that way.

### Build
Build using gradle.

```bash
cd TreePLE-Spring/
gradle build
```

### Deploy
Run deployment [script](../blob/master/TreePLE-Spring/deployment/deploy.sh).

```bash
cd deployment/
bash deploy.sh
```

The backend service should now be running on port 8080.