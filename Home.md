_The documentation will describe project configurations, project structure, code style rules, rules for working with branches, API routes and their response, functional that must be on site_

# Project description

**Welcome to the Gold Fish wiki!**

Gold Fish is a MERN stack application with TypeScript

The aim of this project is to design and implement an online store that will specialize in the sale of digital games, while also offering elements of a discussion forum for the gaming community. Such a store will allow players to conveniently purchase games and at the same time participate in interactive discussions, reviews, exchange of experiences and sharing observations about individual titles.

The website is designed to allow you to search, buy games, view ratings, add ratings and reviews, create an account, view your order history, write a blog, create events, admins can add products, edit them, edit events, blogs and view statistics on orders on the website

The site will also have an adaptive version for all devices, which will help increase the comfort of use for users and expand the audience

# Installation

A quick introduction how to run a project and what commands you can use

## How to install

1. Clone the repo
   ```sh
   git clone https://github.com/Freekson/React-Employees.git
   ```
   Go to backend folder
   ```
   cd backend
   ```
2. Install NPM packages
   ```sh
   npm install
   ```
3. Go to frontend folder
   ```
   cd frontend
   ```
4. Install NPM packages
   ```sh
   npm install
   ```
5. Run backend and frontend command
   ```sh
   npm run dev
   ```

## Other commands

- Run backend only:

  ```
  npm run server
  ```

- Run frontend only:

  ```
  npm start
  ```

- Build project:

  ```
  npm run build
  ```

# Project structure

**backend folder**, this is where the Node.js backend with Express.js is located, including routes, MongoDB database and server logic.

**frontend folder**, inside this folder is the front-end part in React, including components, routing, styles and everything related to the client side of the application.

**README.md**, contains a description of project or repository, using Markdown syntax

## Backend structure

- `models` folder, contains models for database, file names should look like this `nameModel.js`
- `routes` folder, contains main routes, file names should look like this `nameRoutes.js`
- `utils` folder, contains middleware functions, check [Rules for naming functions](#rules-for-naming-functions)
- `node_modules` folder, cointains Node.js libraries for backend
- `package-lock.json, packege.json`, files with Node.js dependencies
- `index.js` main server file
- `.env`, configuration file
- `.gitignore` should look like this:

```
# dependencies
/node_modules

#testing
/coverage

# production
/build

# misc
.DS_Store
.env
.env.local
.env.development.local
.env.test.local
.env.production.local

npm-debug.log*
```

## Frontend structure

- `public` this is a directory that contains static files that are publicly available on a web server
  - `static` stores static files such as images, fonts, styles or other files that should be publicly available on the web server. Each individual file type should be stored in the appropriate folder
  - `index.html` this is the application's main HTML file, which the browser downloads when the page opens. This file usually defines the structure of the web page and includes scripts and styles
  - `favicon.ico` this file represents the site icon that is displayed in browser tabs and bookmarks.
- `src`, this is the root directory of the application

  - `utils` folder, contains frequently used functions on the site, check [Rules for naming functions](#rules-for-naming-functions)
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

# Prettier settings for the project

To configure the Prettier plugin in Visual Studio Code and ensure consistent code formatting across team, follow these steps

1. Install the Prettier plugin

2. Add .prettierrc file in the root directory of project

3. The file should look like this:
   ```
   {
       "trailingComma": "es5",
       "tabWidth": 2,
       "useTabs": false,
       "singleQuote": false,
       "semi": true
   }
   ```

# Rules for naming

Conventions and rules for naming variables, functions, classes, files, and other elements in your code.  
They help improve code readability, understandability, and maintainability, and provide consistency within a project and among developers.

## Rules for naming functions

**Use verbs:**  
Name functions using verbs to describe the action they perform. For example, `getUser, createOrder, updateProduct`.

**Use nouns:**  
Use nouns for functions that return objects or data, `getUserInfo, getProductList`.

**Use camelCase:**  
According to the standard, JavaScript uses camelCase notation, where the first word begins with a lowercase letter and each subsequent word begins with a capital letter. For example, `getUserById, createNewOrder`.

## Rules for naming components

**Use PascalCas:**  
Component names should start with a capital letter, and each word in the component name should also start with a capital letter. For example: `MyComponent, UserProfile, HeaderMenu`.

**Clear and descriptive name:**  
 The component name should clearly reflect its purpose and functionality. This will make the code easier to read and understand.

**Avoid single-letter names:**  
Try to avoid using single-letter names like A, B, etc. unless it makes much sense and makes your code clearer.

**Examples of good component naming:**
`UserProfile, ShoppingCart, ProductList, HeaderMenu`

**Examples of poorly named components:** `Component1 (uninformative name), userprofile (UpperCamelCase not respected), menu (too generic name)`

## Rules for naming types and interfaces

**Use PascalCase:**  
Type and interface names must begin with a capital letter, and each word in a type or interface name must also begin with a capital letter.

**Prefixes and Suffixes:**  
It is useful to add prefixes or suffixes to type or interface names to indicate their data type or purpose. For example, IUser for the user interface or UserType for the user data type.

**Examples of good naming for types and interfaces:** `UserType(for types), IUser (for interfaces)`

**Examples of poorly named types and interfaces:** ` U (too short and uninformative), string (uninformative and conflicts with the built-in data type), userDataType (UpperCamelCase not respected)`

## Rules for naming styles

**The project will use the BEM methodology**

> When using the BEM (Block-Element-Modifier) methodology for CSS and SCSS, following certain class naming conventions is important to ensure your code is structured and maintainable.

Here are the basic rules for class names in SCSS in the BEM methodology:

**Blocks:** names represent a root element that can contain other elements and modifiers. Block names are written in lowercase and separated by hyphens.  
 For example: `button, header, menu`.

**Elements:** Elements represent nested parts of a block and are formatted as a `block__element`. Element names are also written in lowercase and separated by two underscores.  
For example: `button__label, menu__item, header__logo`.

**Modifiers:** Modifiers change the style or behavior of a block or element and are styled as block_modifier or block_element_modifier. Modifier names are written in lowercase and separated by a single underscore.  
For example: `button_primary, menu__item_disabled, header__logo_large`.

**Exception:** States: Sometimes you can use element states instead of modifiers. States usually look like block_is-state.
For example: `button_is-active, menu_is-open`.

## Rules for naming .env variables

**Use capital letters:**  
All characters in .env variables must be written in capital letters for clarity and ease of readability.

**Use underscores to separate words:**  
If the variable name consists of multiple words, separate them with an underscore. For example, `API_KEY`

**Uniqueness and Clarity:**  
Provide unique and descriptive variable names to make it easier to understand their purpose.

Exaple:

```
API_KEY=your-api-key
DB_HOST=localhost
SECRET_TOKEN=your-secret-token
DEBUG_MODE=true
```

# Rules for working with branches

> The project will have 2 main branches, main and develop (they are described below)  
> You need to use your issue key (you can find it in your Jira issue), in this project issue key will start from `GLF-`

**Main**  
This is the master branch that contains the stable and released version of the application or project.  
This branch only stores tested and release-ready versions of your code.  
Used to demonstrate the production version of the application.

**Develop**  
This is a development branch where all changes and new features that are developed by the team are collected.  
This branch may contain unfinished and experimental features.  
Used to integrate and test new changes before they are transferred to main.

## How work with branches and Jira

**_You need to use your isue key instead of JRA-123_**

1. Create a new branch and switch to it: `git checkout -b JRA-123-<new-feature>`
2. Add all changes to index: `git add .`
3. Make a commit describing your changes: `git commit -m "JRA-123 <commit message>"`
4. Push commits to your GitHub branch: `git push origin JRA-123-<new-feature>`
5. Switch back to the develop branch: `git checkout develop`
6. Get the latest changes from a remote repository: `git pull origin develop`

## How merge branches

1. Switch to the target branch (e.g. develop): `git checkout develop`
2. Merge changes from another branch (e.g. JRA-123-new-feature): `git merge JRA-123-new-feature`

# Functionality that should be on the site

- Mobile version
- 15+ different pages
- Filtering by category, price, publisher, date, rewies, discounts and by key words
- Register and login with JWT
- Add products to cart, edit quantity in cart
- Order placement
- Order payment by PayPal
- Promocodes for active users
- User page with loyalty program
- Users can see their orders status in profile
- Users can edit their data
- Users can register for event
- Users can add products for their whishlist
- Authors can write blogs and create events
- Admins can see all users data, and edit it
- Admins can delete blogs and events
- Admins can confirm order delivery for users
- Admins can add new products to DB
- Admins can give users author status
- Main admin can give users admin status, and delete it

# API routes and their response

### Games

**GET** `http://localhost:5000/api/games`, returns all games and their count  
**GET** `http://localhost:5000/api/games/:id`, returns game by ID  
**GET** `http://localhost:5000/api/games/discounted`, returns all discounted games and their count
