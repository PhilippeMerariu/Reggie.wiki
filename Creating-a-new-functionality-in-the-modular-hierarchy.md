# Modules

## Basics
Node.js uses a special type of JavaScript object called a Module. It is similar to a class in Java and allows you to package code and reuse it elsewhere very easily.

Every Module has Exports, these are the things you will have access to from outside of the module. Think of them as public members.

Other .js files can then access the module with the following code at the **top** of the file

`const moduleInstance = require('./file/path/moduleName');`

Now exports can be accessed as follows:

`moduleInstance.foo();`

`let bar = moduleInstance.bar;`

[More Information on Node Modules](https://www.w3schools.com/nodejs/nodejs_modules.asp)

## Project Structure
index.js is the main file of the project, and will run the majority of the code. Think of it as a Java driver class.

index.js accesses all of our command modules through **one** module, called commandStore.js.

commandStore.js references and exports all of our command modules from ./commands.

## Creating a new command

### Creating the module

Creating a command module is as simple as creating a new .js file inside.

For example, say we wanted to create a command r!cheers that send :beers: to the channel.

Create cheers.js inside commands.

Next add the following code at the bottom of the file:

`module.exports = {main: (channel) => {channel.send(':beers:');}, name: 'cheers'}`

This exports two things: a function called main and a variable called name.

main takes (channel) as an argument (this is the discord channel passed by index.js) and calls channel.send();

name is the name and trigger of this command. Calling r!cheers in discord will lead to this module.

### Adding the module to the hierarchy

Now that the hard part is done, head to commandStore.js and add a require:

`const cheers = require('./commands/cheers');`

and add it to the exports by adding it to the comma list in exports.commands

`cheers: 'cheers'`

**Make sure the list is properly comma'd when youre done.**

Last, head to index.js, and find the processMessage function.

Add your module to the if-else chain within the

**First if**  block if your command is called using r!<command>

**Else** if block if your command is passive (e.g: notch).

![If-Else block](https://cdn.discordapp.com/attachments/767839695190360154/768130923929010246/unknown.png)

Follow the same check -> call structure as the other commands.

![](https://cdn.discordapp.com/attachments/767839695190360154/768132575977275412/unknown.png)
