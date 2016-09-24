## From Scratch

1. Install Dependencies
```bash
npm install --save-dev eslint
npm install --save-dev babel
npm install --save-dev babel-plugin-transform-flow-strip-types
```
2. Configure
```
[ignore]
.*/node_modules/fbjs/.*
.*/node_modules/*
.*/app/node_modules/*
.*/app/main.js
.*/app/dist/.*
.*/release/.*
.*/git/.*

[include]
./app/*.js
./node_modules/
```