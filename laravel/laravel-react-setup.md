### Laravel/React

* Create project
```
composer create-project --prefer-dist laravel/laravel my-laravel-react-app
```

* Run project command
```
php artisan migrate
```

### integrate react 

```
run cmd: 
    npm create vite@latest
```

```
### vite.config.js

import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import react from '@vitejs/plugin-react';

export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/css/app.css', 'resources/js/app.js'],
            refresh: true,
        }),
        react({
            include: "**/*.js", // 👈 allow JSX in .js files
        }),
    ],

    server: {  // make auto load on frontend changes
        watch: {
            usePolling: true,
        },
    },
});

```

```
### resources/js/app.js

import './bootstrap';
import React from 'react';
import ReactDOM from 'react-dom/client';

import App from './App';

ReactDOM.createRoot(document.getElementById('app')).render(<App />);

```

```
### resources/views/welcome.blade.php

<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">

        <title>Laravel</title>

        <!-- Fonts -->
        <link rel="preconnect" href="https://fonts.bunny.net">
        <link href="https://fonts.bunny.net/css?family=figtree:400,600&display=swap" rel="stylesheet" />

        <!-- Styles -->

        @viteReactRefresh
        @vite('resources/js/app.jsx')
    </head>
    <body class="" >
        <div id="app"></div>
    </body>
</html>

```



