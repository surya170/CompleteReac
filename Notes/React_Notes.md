Notes : 
==========

=> React latest is 19.x [ delta ]
=> React LTS is 18X [ GA ].
=> React upto 18x are different in library and approach 
=> React 18x version is a complete re write of react 
=> React is backward Compatable

we Can use React in existing web application
For one page we can use react and for one page for angular there is no problem 


  React in existing web application

  1. install Node.js on your PC. make sure that the versio of Node is 14x above.
  2. Developers require Node.js to build web Apps, Servers, CLI tools and Scripts.
  3. Install Node js gets a Package Manager [ NPM ]
  4. Package Manager is used for  whatever plugin need to install or delete 


  What is Nodejs 

  -   https://nodejs.org/
  
  - After instlal Check the version from Command Prompt
      > node -version
      > npm  -version

  - Download and install Visual Studio Code Editor 

  Plugins need for inital Design 

  -> Live Server 
  -> vscode-icons
  -> intelliSense for CSS class name in HTML 
  -> Live Preview

  React cannot run on file System
  Running on File System is nothing but we can develop the html and run on that html but for react not like that it should be run on server.


- Create a new WEB Application
     - Create a new folder for application.
     - In My case i have Choose D Folder under the path [ D:\PROGRAMS\UI\REACTJS> ] 
     - Setup traditional web application development [ DEV ] environment.

     a) Setup Package.json 
         > npm init -y 
     b) ADD "README.md"
     c) Add Folders 
           - public [ for static resource like html , images, docs ]
           - src [ for dynamic resource like CSS , js, SCSS,.jsx,ts,.tsx]
        
 Note:  In Production [ PROD ] env the file system is diffrent we will see later how to set for PROD env

- Add Following pages into public folder 
    a) index.html
    b) home.html 

 5. Enable React in Home Page or any Web Page the minimum basic reuired libraries
      a) react 
      b) react-dom 
      c) babel

 6. "react" is the core library to enable react in page. it contains all basic react methods.
 7. "react-dom" is virtual DOM library.it means it is used for creating Virtual DOM.
 8. "babel" is a JavaScript compiler for React.
 9. Other JavaScript compiler node and v8 and two more are [ JIT , AOT]
 10. To use React in any web page these are the required libraries

 Note: To use above libraries we have 2 ways 
        1. Directly access from the Server CDN 
        2. To Download  and Use


  1. Directly access from the Server CDN 
        React 18x CDN is availiable on  https://legacy.reactjs.org/

     Example : 
            <script crossorigin src="https://unpkg.com/react@18/umd/react.development.js"></script>
            <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>

   - We need compiler also to compile react code 
      so for these we can go for babel and we can get from it  Link is below for it.

      https://babeljs.io/docs/babel-standalone

   - Example: 
         <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

-  React.js is a JavaScript library, if JavaScript is not enabled in browser, if accidently disabled on the broswer 
   plz tell to browser by using <noscript> tag 

-  Here we are not Directly interacting with DOM.
- We will create Virtual DOM and render the content and we will push into DOM.
- We will create Virtual DOM and later we update into actual DOM. Where we need to Update in Actual DOM.
- We have to create one container and id with "root" 


- Add a root into your webpage to handle the components from Virtual DOM. 
     <div id="root"></div>



  Upto 17 version these the way to render 

  Example : 

<head>
  
    <script crossorigin src="https://unpkg.com/react@18/umd/react.development.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

    <script type="text/babel">
        //  Upto react 17 version we use ReactDOM.render()
        ReactDOM.render("Welcome To React",document.getElementById('root'));
    </script>
     
</head>
<body>
    <noscript>Please Enable JavaScript on Your browser</noscript>
    <div id="root"></div>
</body>
</html>


- In 18x Version we have to create like the 

   const root = ReactDOM.createRoot(document.getElementById("root"));
   root.render("hello React !!")

- From 19 version no CDN Support so we need setup entire module system and use 


2. Downloading libraries for React in existing web application. 
    a. Open terminal and run the command 
        > npm install react@18  react-dom@18 --save 

    b. npm install @babel/standalone  --save

 - libraries are copied into "node_modules" 

   and use umd module system
- You have to link the suitable module for your application.
- React 18 provides CJS and UMD module System.
        CJS - Common Js 
        UMD - Universal Module Distributioin
- NPM default enabled with UMD in your project hence  link the libraries from UMD 
      
    <script src="../node_modules/react/umd/react.development.js"></script>
    <script src="../node_modules/react-dom/umd/react-dom.development.js"></script>
    <script src="../node_modules/@babel/standalone/babel.js"></script>


D:\PROGRAMS\UI\REACTJS\Notes\react_strcture_.png

Refer the image 

Components in React 
====================
1. React is Component based.
2. A Component comprises 
 a) Presentation 
 b) Styles
 c) Functionality 
3. Presentation is by using HTML.
4. Styles are by using CSS.
5. Functionality by using JavaScript & TypeScript.
6. Components uses pre-defined services to handle various funcionalities, which include 
      a) Form Services 
      b) Validation Services 
      c) API Services
      d) Routing Services etc...

Creating Component : 
==========================

1. React component can be designed by using Class or Function 
2. Classes are supported but not recommended in modern React.

   Syntax:    
                function ComponentName(){

                }
                class ComponentName(){

                }
 Function Component Rules :: 
=============================

 1. it can be defined as declaration or expression 

 Syntax : declaration 

               function Component(){

               }
Syntax: expression 
        
          const ComponentName = function(){

          }
2. it's name must start with an uppercase letter 
3. it can't be void type
4. it must return a value through a function.
5. it must return a function with markup.

  Example : 
                    function Name(){
                         return function() {

                         }
                    }

                    function Name(){
                        return () -> {};
                    }
 6. Markup must be in one fragment. 

   Syntax : 
       function Login() 
       {
           return(
               <div>

               </div>
           );
       }
7. The Markup returned by component function is known as jsx.
8. Every component function must return JSX element.
 
  Syntax: 
             function Login() {
                 return(
                     <h2>React </h2>   <!-- invalid : Multiple Fragments -->
                     <p>Javascript</p>
                 )
             }

9. JSX markup can't have void elements.
   <img>  // invalid 
   <img></img> // valid
   <img/>
   <input type="text"/>

10. Every Element must end in JSX.
11. JSX element can't use attributes.you have to use only properties.
  example : 
   <img class="img-fluid"/>   // invalid 
   <img clasName="img-fluid"/> // valid 
12. 

 


Important words  to learn
====================
Any product relase Process and versions 
  pre-plan
  alpha
  beta 
  Release Candiate 
  RTM [ Release To Marketing]
  GA[ General Availiability ]
  Production or Live Release  aka [ also know as ] Gold

  
Back ward Compatable 
Side by side execution




