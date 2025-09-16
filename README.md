# Practice 1.1 - Installing and configuring Web Development Tools

### 2DAW - DWEC Bilingual. 

> **Dafne Cabrera Sanz**:  

#### Files included in this repository:

Ennumerate and explain each one of the files included in this repo.

- File 1
- File 2
- Etc...

#### Instructions: 

- Fill your name and lastname and answer the questions in the current `README.md` file. You have to submit the activity as a GitHub repo link that has to include the 

- You can add images to this tocument with the syntax:

    ```md
    ![Text to display](link/to/the/image)
    ```

- Any other question about Markdown language you can find in the [Markdown Cheat Sheet](https://www.markdownguide.org/cheat-sheet/)

### Install and configure VSCode

1. **Install `VSCode` in your computer**.
2. **Create a new folder called `p1.1-frontend-tools`and open it as a workspace in VSCode. Copy the current `README.md` inside it**.
3. **What functionalities do the following VSCode extensions add?**
   - **Bootstrap 5 quick Snippets**
    Provides code shortcuts to quickly generate Bootstrap 5 components. You type a short command and it automatically inserts the complete HTML structure.  
   - **Live Server**
    Creates a local server that automatically refreshes your web page in the browser every time you save changes to your files. Eliminates the need to manually refresh. 
   - **Prettier**
    Automatic code formatter that maintains consistent styling. Organizes spaces, indentation, and code structure uniformly. 
   - **Markdown All in One**
    Enhances the Markdown writing experience by adding real-time preview, keyboard shortcuts, and navigation tools. 
4. **Install the extensions listed in the previous point in VSCode**.
![](img\uno.png)
![](img\unodos.png)
5. **What other extensions do you know that you consider interesting for developing in JavaScript**?
   **Angular Language Service:** Official Angular support for templates and components.
   **Material Icon Theme:** Better file and folder icons.
6. **Find in VSCode the option in `Settings` to `Format On Save` and activate it. What effect has this option?**
   When Format On Save is activated, VSCode automatically formats your code every time you save a file.
   ![.](img\dos.png)

### Create a Hello World in JS

7. **Create an `index.html` file inside your worspace folder.**
   ![](img\tres.png)

8. **Create the basic html structure using the `!` snippet and change the title to 'Hello World'**

    ```html
    <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="UTF-8">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <title>Hello World</title>
    </head>
    <body>
      
    </body>
    </html>
    ```

![](img\cuatro.png)

9.  **Create a new file called `app.js` and add this two lines**

    ```js
    console.log("Hello Console!")
    document.body.innerHTML = "<h1>Hello document!<h1>"
    ```

![](img\cinco.png)

10. **Import the script in your html using one of the techniques explained in class. Explain here the technique, show the code and justify why did you choose this technique**.
    External script technique means placing your JavaScript code in a separate .js file and linking it to your HTML document using the tag.
![](img\seis.png)
I chose it because the file was external and this technique is considered a best practice for modern web development.

1.  **Launch `index.html` in Live Server and check that the script is running. Click right button and select inspect to show the developer tools and take a look on the console.**
   ![](img\siete.png)
    
2.  **Change some message in the JS code and sava changes. You can check that Live Server refreshes the web page.**
![](img\ocho.png)
![](img\ochodos.png)


### Create a simple form with Bootstrap 4. 

13. **At this point, we are going to create a page called `form.html` starting from the `Bs5-$` template provided by the Bootstrap extension we added. What files does this template import in the html by default?**
    ![](img\nueve.png)
    Bootstrap CSS for styling, Popper.js for interactive components like dropdowns and tooltips, and Bootstrap JS for component functionality.

    
14. **Create a `<div>`with the class `.container` to wrap all the sections in the web page**
![](img\diez.png)
  
15. **Add a standard navigation bar inside the nav area using the `bs5-navbar-standard` snippet inside the container**
    ![](img\once.png)

16. **Inside the main area create a form using Bootstrap to collect data from a new user who wants to register at an academy that offers courses. We can copy code from [Bootstrap Documentation](https://getbootstrap.com/docs/5.0/forms/overview/)**. 
 ![](img\doce.png)
 ![](img\trece.png)

### Install Git, and upload your repository to GitHub

17. **Install [git](https://git-scm.com/) in your computer**.
    
18. **Init the git repository**
    ![](img\catorce.png)
19. **Log in to your GitHub account provided by IES Azarquiel**
   
20. **Follow the teacher on GitHub at the following link: [https://github.com/jeatzr/](https://github.com/jeatzr/)**
    ![](img\quince.png) 
    
21. **Create a new empty repository on GitHub named `p1.1-frontend-tools`.**
    ![](img\dieciseis.png) 
    
22. **Follow the instructions in the command line provided by GitHub to add your files, create the first commit and push it. Notice that in out case we have to add all files to the staged area with `git add .`, not just`git add README.md`** 
    ![](img\dicecisiete.png)

23. **To finish, submit the link of your GH repo to the task in our Classroom.**