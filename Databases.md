This bot brings a full automated file-based database system with it. It is a simple key, value based system. You can add Objects by calling **DataBase#append("Key", myObject);**

How to create a new database and write a string into it:

        final DataBase dataBase = discordBot.getDataBaseManager().createDataBase("TestDataBase");

        dataBase.append("MyDataBaseTest", "Hello");

        discordBot.getDataBaseManager().saveDataBase("TestDataBase");

Get the string from the Database is not very difficult:

        discordBot.getDataBaseManager().getDataBase("TestDataBase").getString("MyDataBaseTest");

How the file will be look like:

`{`
  `"dataBaseEntry": {`
    `"MyDataBaseTest": "Hello"`
  `}`
`}`