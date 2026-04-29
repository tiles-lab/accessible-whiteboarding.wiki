Welcome to the accessible-whiteboarding wiki!

# Installation
## In your terminal, clone the git repository.
```sh
git clone git@github.com:tiles-lab/accessible-whiteboarding.git
```
## `cd` into the repo and install dependencies

```sh
cd accessible-whiteboarding
npm install
```

## Run the dev server
```sh
npm start
```

On the browser, go to `https://localhost:3000/app.html` to view the app. It should be displaying the sample data used for development.

# Deployment
This prototype is a static app built using Miro's `create-miro-app` script, so most of the server and deployment functions have been set up. Deploying it mostly consists of hosting on any platform that allows static app serving. We chose Cloudflare for simple deployment.

## Create an account on Cloudflare
Go to the [Cloudflare Dashboard](https://dash.cloudflare.com/login) and sign up.

## Build a production version
Open your terminal in your `accessible-whiteboarding` repository and run the following command:
 
```sh
npm run build
```
This will build all static assets in the `dist` folder by default.

## Install Wrangler globally
Wrangler is Cloudflare's CLI for cloud deployment which makes deployment very easy to do from the terminal.

```sh
npm install -g wrangler
```

## Authenticate Wrangler
```sh
wrangler login
```

## Push the static assets to Cloudflare
Defining a project name will automatically create that project in the Cloudflare dashboard and assign it a human-readable URL. This makes it easier to track changes for future deployments.

```sh
wrangler pages deploy ./dist --project-name=miro-a11y-wb
```

## Prototype URL 
In the Cloudflare Dashboard > Build > Workers & Pages, you will see the list of deployed apps. In my dashboard, my app was assigned the https://miro-a11y-wb.pages.dev/ URL, which I can use to view my prototype in a browser and link it to Miro.

# Make app accessible in Miro
Now that I have a URL, 

# Known Limitations

- The Miro Web SDK does not provide access to the title of the board.