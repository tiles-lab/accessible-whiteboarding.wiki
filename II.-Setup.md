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

## Build a production version
Open your terminal in your `accessible-whiteboarding` repository and run the following command:
 
```sh
npm run build
```

This will build all static assets in the `dist` folder by default.

<img alt="image" src="https://github.com/user-attachments/assets/17fc16bc-6fb9-4719-ac0b-ed8849bd7154" />

## Create an account on Cloudflare
Go to the [Cloudflare Dashboard](https://dash.cloudflare.com/login) and sign up.

## Install Wrangler globally
Wrangler is Cloudflare's CLI for cloud deployment which makes deployment very easy to do from the terminal.

```sh
npm install -g wrangler
```

## Authenticate Wrangler
```sh
wrangler login
```
This will open up the browser to log you in. Once successful, you can go back to the terminal to continue deployment.

## Push the static assets to Cloudflare
Defining a project name will automatically create that project in the Cloudflare dashboard and assign it a human-readable URL. This makes it easier to track changes for future deployments.

```sh
wrangler pages deploy ./dist --project-name=miro-a11y-wb
```

## Manage deployments in the Cloudflare Dashboard 
In the Cloudflare Dashboard > Build > Workers & Pages, you will see the list of deployed apps. In my dashboard, my app was assigned the https://miro-a11y-wb.pages.dev/ URL, which I can use to view my prototype in a browser and link it to Miro.

<img width="1275" height="683" alt="image" src="https://github.com/user-attachments/assets/a7a2de7d-e3cf-404d-9bca-ffd0af3d20ca" />

# Declare the app on Miro
## Switch to a Development team
Miro requires an app to be assigned to a Developer team. You may be part of multiple teams, so you will need to switch over to a Development team.  

Go back to the Miro dashboard. At the top-left of the screen, hover over to a Development team and click on the gear icon.

<img width="1224" height="628" alt="image" src="https://github.com/user-attachments/assets/a1922d30-b839-4e2f-a06a-fb213c72ef4d" />

## Go to Profile settings
At the top-right of the screen, click on your avatar and click `Profile`.
<img width="1221" height="633" alt="image" src="https://github.com/user-attachments/assets/75e859bb-2717-4a13-8e87-ed978448ff3e" />

## Open `Your apps`
In your profile settings, click on the `Your apps` tab to manage your apps.

<img width="656" height="568" alt="image" src="https://github.com/user-attachments/assets/ae9dfef7-9edf-4128-ad80-f7d949ab8682" />

## Create a new Miro app
Click on `Create new app`. This will open a dialog box to enter details such as your app name and team. In our example, we named it `Accessible Whiteboarding (Dev)`.
You need to assign the app to a Miro developer team.

Create one if you do not have one yet. Miro requires apps to be assigned to one.

<img width="1233" height="645" alt="image" src="https://github.com/user-attachments/assets/90f78875-7e5d-40dd-85ec-512f934a2507" />

## Set up the App URL
Once created, Miro will redirect you to the app settings. Here, you can assign it a URL, board permissions, and configure other options. 

Under `App URL` settings, copy and paste the domain of the deployment assigned in Cloudflare. Hit `Save`.

<img width="677" height="202" alt="image" src="https://github.com/user-attachments/assets/346683d8-d969-4d01-9c9f-24178a766c01" />

## View the prototype in a Miro board
The app should now be accessible in a Miro board that belongs to the development team you assigned the app to.

Open a Miro board. Click on the purple plus (+) button in the left toolbar to view available Miro apps.
`Accessible Whiteboarding (Dev)` should be listed below. Use the search box to find it more easily.
Pinning it will move it to the top of the list for easier access.

<img width="523" height="643" alt="image" src="https://github.com/user-attachments/assets/d1512fec-2d90-4ed8-8546-02ea64ee2e3c" />

## Use the prototype
Clicking on the `Accessible Whiteboarding (Dev)` list entry will open the app in a left panel.

<img width="1227" height="646" alt="image" src="https://github.com/user-attachments/assets/e1e9416d-0647-44e1-b5a2-451d12acc13e" />

# Updating the app
Simply rebuild the production version of the app and push the static assets using Wrangler.

```sh
npm run build

wrangler pages deploy ./dist --project-name=miro-a11y-wb
```

# Sharing the app outside the team
While the app is still in Draft state, it will not be installable from Miro's Marketplace, but a link can be shared to install it to teams outside of ours.

Go back to `Your apps` and open the prototype settings from the list.  
<img width="1075" height="367" alt="image" src="https://github.com/user-attachments/assets/b1ce0c45-ff71-46d0-97fb-34bd4ac37c41" />

Scroll to the bottom and until you see the `Share app` section. Hit `Copy`.  
<img width="670" height="184" alt="image" src="https://github.com/user-attachments/assets/1a6825e2-bb84-4476-a593-7967564d0a77" />

In a new browser tab and open the copied link, which will prompt you to select a team to share the app to.  
Note: It does not have to be a Dev team for the app to be used.

<img width="507" height="611" alt="image" src="https://github.com/user-attachments/assets/de3d4f0d-5b88-468d-bc43-91c698f639d9" />

The app should now be accessible in boards under that team.