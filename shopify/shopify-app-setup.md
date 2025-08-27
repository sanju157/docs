
# Create shopify app
* step-1
- [clone shopify app template repo](https://github.com/Shopify/shopify-app-template-php)|
```
- Go to /web
- remove dir frontend @ 800eb86
```
- [clone Frontend repo](https://github.com/Shopify/shopify-frontend-template-react/tree/800eb8691cb9585e6f14e8fb940d87ebe0f34e9d)


- Got to partner and crete app manually

* step -2
- create env into /web
```
APP_NAME="Shopify PHP App"
APP_ENV=local
APP_KEY=
APP_DEBUG=true

LOG_CHANNEL=stack
LOG_LEVEL=debug

DB_CONNECTION=mysql
DB_USERNAME=root
DB_PASSWORD=root
DB_DATABASE=demo
DB_FOREIGN_KEYS=true

SHOPIFY_API_KEY=86995e51e4a24be4cf619139bbd7f8bc
SHOPIFY_API_SECRET=912134396a9077ba378c092c2e0ab
SCOPES = write_products,read_themes,write_themes,read_customers,write_files
```

* step-3
- run below commands
```
project root
    - npm install
cd /web
    - composer install
    - php artisan migrate
    - php artisan key:generate
cd /frontend
    - npm install

setup scopes into shopify.app.toml
scopes = "read_customers,write_files,write_products,write_themes"
then run commands
- shopify app deploy
```

* start app 
```
goto the root
- npm run dev
```

