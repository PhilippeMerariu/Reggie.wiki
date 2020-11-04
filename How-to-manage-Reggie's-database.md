# Reggie's Database
To store and organize our data, we are using **Google Firestore**, a dynamic and online database.

## Firestore Organization
Data is organized in a 3-layered structure:
1. Collections
2. Documents
3. Fields

The relationship between them, from top-to-bottom, is **one-to-many**.
That means that 1 collection can have many documents, which can have many fields.

## How to Read/Write to Database
Firestore has an API that is used to read and write data to it.
All access to the database will be done using **asynchronous requests in JavaScript**.

Users with given access will be able to see the database online, and could add/edit/delete any values from the browser.

### Read
Here is an example of how to read the fields from a specified document.
```
//how to access firestore collection
let user = db.collection('Collection_Name').doc('Document_Name').get()
.then(snapshot => {
     if (snapshot.empty) {
          console.log("empty");
          return;
     }  
     console.log("success");
     console.log(snapshot.data()); //outputs fields from document in JSON format
})
.catch(err => {
     console.log("error: " + err);
});
```

### Write
Here is an example of how to add/update the fields from a specified document
```
//how to add a Document + Files
db.collection('Collection_Name').doc('Document_Name').set({
     //Field + Values in JSON Format (field_name: field_value)
     firstName: 'Hello',
     lastName: 'World'
})
.then(() => {
     console.log("success");
})
.catch(err => {
     console.log("error: " + err);
})
```

If the collection or document specified **does NOT EXIST**, it will be **automatically created**.

## How to create a Reggie Command to access Database
In _index.js_, there is a Firestore reference `db`.

Pass that reference as an argument to the command: `commands.time.main(channel, db);`

Then the Firestore API call can be made in the command function.





