# Release snapshots && npm

0. `npm install`
1. Make sure that pom.xml & package.json versions are the same;

**IMPORTANT**

```
# package.json
  "version": "3.5.0-betaX",

# pom.xml
<version>3.5.0-betaX-SNAPSHOT</version>
```

2. `mvn clean package`
3. `grunt`
4. `git commit`
5. `mvn release:prepare`

5.1. Agree with questions

6. `git push`
7. `npm login`
8. `npm publish`
