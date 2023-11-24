# Frontend commands

1. Run backend and frontend command
   ```sh
   npm run dev
   ```
2. Run test
   ```sh
   npm test
   ```
3. Run frontend only
   ```sh
   npm start
   ```
4. Build project
   ```sh
   npm run build
   ```
   
# Frontend structure

- `public` this is a directory that contains static files that are publicly available on a web server
  - `static` stores static files such as images, fonts, styles or other files that should be publicly available on the web server. Each individual file type should be stored in the appropriate folder
  - `index.html` this is the application's main HTML file, which the browser downloads when the page opens. This file usually defines the structure of the web page and includes scripts and styles
  - `favicon.ico` this file represents the site icon that is displayed in browser tabs and bookmarks.
- `src`, this is the root directory of the application

  - `utils` folder, contains frequently used functions on the site, check [Rules for naming functions](https://github.com/Freekson/GoldFish/wiki/Rules-and-Settings#rules-for-naming-functions)
  - `redux` folder for redux related files
    - `stateName`, folders with the names of the states that are written in them, like `cart, order, user`
      - `slice.ts` includes slice for a given state
      - `types.ts` incluse types for a given state
    - `store.ts` file that creates and configures the Redux Store, combining all the reducers and applying middleware if necessary
  - `pages`, this is where the page components of your application are placed
    - `NamePage` names of folders must be in PascalCase and ends with word Page, for example `HomePage, ProfilePage`
      - `index.tsx` main file of page-component
      - `Name.module.scss` styled component file, name must be the same as in main folder
  - `components`, this is where the components of your application are placed
    - `ComponentName` names of folders must be in PascalCase and briefly but clearly describe the component, for example `Laout, Header, CheckoutSteps, MessageBox`
      - `index.tsx` main file of component
      - `Name.module.scss` styled component file, name must be the same as in main folder
  - `@types` used to store TypeScript type declaration files

    - `assets.d.ts` should looks like this:

    ```
    declare module "*.svg" {
        const content: any;
        export default content;
    }

    declare module "*.png" {
        const content: any;
        export default content;
    }

    declare module "*.scss" {
        const content: Record<string, string>;
        export default content;
    }
    ```

  - `index.tsx` this is the entry point into application where the root App component is rendered
  - `App.tsx`, this is the root component
  - `types.ts`, file with common types for application

- `build` this is the directory where the generated and optimized files of project are located after the build process
- `node_modules` folder, cointains Node.js libraries for frontend
- `package-lock.json, packege.json`, files with Node.js dependencies
- `.gitignore` should look the same as in the backend
- `tsconfig.json`, TypeScript configuration file, should look like this:

```
{
  "compilerOptions": {
    "target": "es5",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "noFallthroughCasesInSwitch": true,
    "module": "esnext",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx"
  },
  "include": ["src", "src/@types", "src/data.ts"]
}

```