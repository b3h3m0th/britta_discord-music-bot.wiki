### 1️⃣ Clone the Repository

```
git clone https://github.com/b3h3m0th/britta_discord-music-bot.git
cd britta_discord_music-bot
```

### 2️⃣ Install Java

Britta should be running perfectly fine with any Java version above Java 13.0. <br>
If you encounter issues with your Java version use Java 13.0.5. Thats the version used in Development. <br>
You can **[install Java 13.0.5 here](https://www.azul.com/downloads/zulu-community/?version=java-13-mts&architecture=x86-64-bit&package=jdk)**.

### 3️⃣ Edit the config.ts

In order to make Britta run properly you have to create a new file called `config.ts` in the `src/` folder. <br>
There is a `config.example.ts` file provided at that very location. Use that file as a blueprint for your configuration

### 4️⃣ Install packages

Install the necessary npm packages in your terminal: `npm i`

### 5️⃣ Setup MongoDB

If you don't have a MongoDB account yet just head over to **[mongodb.com](https://www.mongodb.com)** and create your free account. Then create a new Project and a Cluster. Finally create a new Database inside that Cluster. Copy your connection-string and paste it into the `config.ts` file. You can find the connection-string by clicking `Connect Cluster` -> `Connect your application` -> select `Node.js` from the dropdown menu.
Common error fixes are changing the Network-Access to 0.0.0.0/0 which means that everybody can connect to the database with your connection string.

### 6️⃣ Start Britta

Starting Britta should be as easy as typing `npm start` in your terminal 

### 🎉 Thank you for using Britta

