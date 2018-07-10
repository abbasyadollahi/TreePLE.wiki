The process for building and deploying the Web frontend are outline on this page.

### Dependencies
* [npm](https://www.npmjs.com/)
* [Node](https://nodejs.org/)
* [Apache Web Server](https://httpd.apache.org/)

### Build
Run build [script](../blob/master/TreePLE-Web/deployment/build.sh).

```bash
cd TreePLE-Web/deployment/
bash build.sh
```

### Deploy
Run deployment [script](../blob/master/TreePLE-Web/deployment/deploy.sh).

```bash
bash deploy.sh
```

The Web frontend should now be accessible on port 8087.