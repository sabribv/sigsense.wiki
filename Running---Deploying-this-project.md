This project can be tested by either running it or deploying it in a local web server, such as NGINX.

1. Clone or download the code from this repository
2. Navigate to the dowloaded root folder
3. Install packages running the following command
`npm install`


### Run locally:
1. Run the following command:
`npm run start`
2. Open a browser and navigate to http://localhost:4200


### Deploy in NGINX:
1. Run the following command:
`npm run build`
2. Once the build process has finished, copy the files in /dist/assets into NGINX's html directory.
3. Open a browser and navigate to the configured page in your NGINX configuration.
