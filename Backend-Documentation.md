# Backend commands

1. Run backend only
   ```sh
   npm start
   ```
2. Run test
   ```sh
   npm test
   ```

# API routes and their response

## Games

**GET** `/api/games`, returns all games and their count  
**GET** `/api/games/combined-top`, returns 4 most rated and 4 most discounted games, used in MainPage  
**GET** `/api/games/:id`, returns game by ID  
**GET** `/api/games/product-page-combined/:id`, returns game by id, and max 4 games from similar category  
**GET** `/api/games/top-categories`, returns 5 categories with most games, used in MainPage and Header  
**GET** `/api/games/categories-count`, returns all categories with it name and games count  
**GET** `/api/games/publishers-count`, returns all publishers with it name and games count  
**GET** `/api/games/ratings-count`, returns all ratings with games count  
**GET** `/api/games/filtered?{params}`, returns filtered games, params example  
_categories=%5B"Action"%5D&publishers=%5B"Rockstar%20Games"%5D&ratings=%5B4%5D&discounted=true&min=10&max=60&sort=newest&search=red%20dead_

## User

**POST** `/api/users/register`, route for register and then login to your account  
**POST** `/api/users/login`, route for login to your account

# Backend structure

- `models` folder, contains models for database, file names should look like this `nameModel.js`
- `routes` folder, contains main routes, file names should look like this `nameRoutes.js`
- `utils.js` file, contains middleware functions, check [Rules for naming functions](https://github.com/Freekson/GoldFish/wiki/Rules-and-Settings#rules-for-naming-functions)
- `node_modules` folder, contains Node.js libraries for backend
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