## Who is the guide for?

If you are developing a Typescript NodeJS project and you want to configure root imports, both on your code and for your Jest tests, then this post is for you.

## What are root imports?

In a nutshell, **root imports** let you do this `@/infrastructure/clients/dynoClient` instead of this `../../dynoClient`.
Looking for a longer version? Check this great blog [by Jennifer Fu](https://levelup.gitconnected.com/understand-and-configure-absolute-import-paths-in-javascript-5cde3be2630d).

## How to configure Root Imports on a NodeJS Typescript Project

To configure root imports on your typescript project you need to do exactly 2 things (i) you need to tell your Typescript Transpiler (`tsc`) how to resolve the `@/*`, (ii) you need to tell your Jest code transpiler (`ts-jest`) how to resolve the `@/*` as well.


***

**tsconfig.json**
```json
{
  "compilerOptions": {
    "baseUrl": "./src",
    "rootDir": "./src",
    "paths": {
      "@/*": [ "./*" ]
    }
  }
}
```

Given paths are resolved relative to the `baseUrl`, when `paths` are specified, `baseUrl` also needs to be specified ([ref here](https://www.typescriptlang.org/docs/handbook/module-resolution.html#path-mapping)).

Additionally, to Typescript. You also need to tell Jest (`ts-jest`) how to properly resolve your modules.


***


**jest.config.ts**
```js
{
  preset: "ts-jest",
  moduleNameMapper: {
    '@/(.*)': '<rootDir>/src/$1'
  }
}
```

The configuration above, basically tells your jest to resolve all paths under `@/` under `<rootDir>/src`.

That's all folks. If the above didn't quite work for your project setup, let me know [via Stackoverflow](https://stackoverflow.com/questions/ask).
