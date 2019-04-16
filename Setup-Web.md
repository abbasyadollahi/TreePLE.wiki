The process for building and deploying the Web frontend are outline on this page.

### Dependencies
* [npm](https://www.npmjs.com/)
* [Node](https://nodejs.org/)
* [Apache Web Server](https://httpd.apache.org/)

### Install SSL Certificate
Run installation [script](../blob/master/TreePLE-Web/ssl/certify.sh).

```bash
cd TreePLE-Web/ssl/
bash certify.sh
```

### Build
Install required Node packages and build.

```bash
cd TreePLE-Web/
npm install
npm build
```

The Web frontend should now be accessible on port 5000.