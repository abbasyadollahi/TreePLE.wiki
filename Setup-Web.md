The process for building and deploying the Web frontend are outline on this page.

### Dependencies
* [npm](https://www.npmjs.com/)
* [Node](https://nodejs.org/)
* [Apache Web Server](https://httpd.apache.org/)

### Build
Run build script.

```bash
cd TreePLE-Web/deployment/
bash build.sh
```

### Deploy
Run deployment script.

```bash
bash deploy.sh
```

The Web frontend should now be accessible on port 8087.