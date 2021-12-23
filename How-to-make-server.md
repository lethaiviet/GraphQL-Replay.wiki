## Step by Step to make a server
1. Setup project

From `server` directory, run the following command to generate `package.json`

```bat
npm init -y
```

2. Add dependencies

> a. TypeScript and Express framework

+ Install TypeScript and express framework

```bat
npm install express --save
npm install typescript ts-node @types/node @types/express --save-dev
```

+ Config TypeScript

```bat
npx tsc --init
```

```json
//config the output directory in tsconfig.json
{
  "compilerOptions": {
    ...
    "outDir": "./build",
  }
}
```