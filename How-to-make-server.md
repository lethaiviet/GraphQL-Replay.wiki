# Step by Step to make a server
## 1. Setup project

From `server` directory, run the following command to generate `package.json`

```bat
npm init -y
```

## 2. Add dependencies

### a. TypeScript and Express framework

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

### b. Config VC code to debug

+ Install tsc-watch

```bat
npm install tsc-watch --save-dev
```

+ Add field "dev-watch" to the `package.json` file

```json
  "scripts": {
    "dev-watch": "tsc-watch --onSuccess \"node build/index.js\""
  }
```
+ Run debug on VS code

<details><summary>The way 1</summary>

> Click `Debug` button > Select `dev-watch`
> > ![The way 1](https://user-images.githubusercontent.com/59600580/147229757-1aef6854-13bd-4795-8806-a00d92daacdc.png)

</details>

<details><summary>The way 2</summary>

> Click `Run and Debug` > Click `Create a launch.json file`
> > ![image](https://user-images.githubusercontent.com/59600580/147230051-80d7e300-68fd-4694-a268-178c85094d2e.png)

> Copy and paste with the content below
> >```json
> > //launch.json
> > {
> >     "version": "0.2.0",
> >     "configurations": [
> >         {
> >             "type": "node-terminal",
> >             "name": "Debug",
> >             "request": "launch",
> >             "command": "npm run dev-watch",
> >             "cwd": "${workspaceFolder}"
> >         }
> >     ]
> > }
> > ```

> Finally, Click `Debug`
> >![image](https://user-images.githubusercontent.com/59600580/147231804-acd0ed7f-5c64-4fdd-be72-72757f01618e.png)

</details>

NOTE: We can pick one of 3 ways on [here](https://devimalplanet.com/how-to-build-and-run-typescript-watch-mode).

### c. Install `Not a real DB` lib
- a fake Database for node.js that stores data in local JSON files.

```bat
npm install notarealdb --save
```

### d. Add [dotenv](https://www.npmjs.com/package/dotenv) lib 
- Read all ENV variables from file .env

```bat
npm install dotenv --save
```
