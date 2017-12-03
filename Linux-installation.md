# Linux installation

## Step 1
Download and run installer script
`bash <(wget --no-check-certificate -O - 'https://cdn.rawgit.com/DRSchlaubi/discordrpc-client/fbd18f1e/installer.sh')`

## Step 2 
Create Discord application and enable rich presence
Create application: [https://discordapp.com/developers/applications/me/create](https://discordapp.com/developers/applications/me/create)
Enable RCP:
 ![](https://i.imgur.com/NozxqTP.png)

## Step 3 Upload images
![](https://i.imgur.com/Oq1ugw3.png)
1. Upload image
2. Specify "key"
3. Click on "Upload Asset"
![](https://i.imgur.com/undefined.png)

## Step 4 Edit config
open `config.json` and change values of config key 👍 

Now start the client with `node app.js` in the directory where you have downloaded the client