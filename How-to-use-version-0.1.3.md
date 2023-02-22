Assuming that you already have FlaskSquared installed, you can follow this guide to see how to use it.

**Importing the package:**
    
    `from FlaskSquared import ezFlask`

**Creating a page:**

    `ezFlask.createPage(htmlFile, path)`
     
***

     For example, if I want to make a page called 'login' with the file 'login.html',
     I would use `ezFlask.createPage('login.html', 'login')`

***

**Creating a page _with data_:**

    `createPageWithData(htmlFile, path, data)`
     
***

     For example, if I want to make a page called 'login' with the file 'login.html' and the data (variable in this case)'username',
     I would use `ezFlask.createPageWithData('login.html', 'login', username)`

***
