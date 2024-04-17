https://www.educative.io/courses/learn-html-css-javascript-from-scratch/what-is-html
### Vanilla JS

* The term Vanilla JavaScript basically means JavaScript without frameworks or libraries.

* When someone says something is made in vanilla JS, it means it has been coded from scratch, without dependencies such as jQuery.

* The term “vanilla JS” has been popularised by this parody website: [Vanilla JS](http://vanilla-js.com/). It pretends it is some kind of extremely powerful framework, and when you try to download it, you get an empty JavaScript file. The author claims this framework is loaded by default in all browsers, and proudly specifies all the features JavaScript, as a language, has.

* Is it different than regular JavaScript? It is the regular JavaScript. I hope that answers your question.

### JavaScript
* JavaScript is High-level, Object-Oriented, Multi-Paradigm programming language.
1. **Object-Oriented** - the language is mostly based on the concept of objects
2. **Multi-Paradigm** -  it's so flexible and versatile, that we can use all kinds of different programming styles, such as imperative and declarative programming. And these different styles are just different ways of structuring our code, basically.

* JavaScript is a programming language that's used for a variety of purposes, including web development, web apps, dynamic websites, game development, and more.

* JavaScript is a dynamic computer programming language. It is lightweight and most commonly used as a part of web pages, whose implementations allow client-side script to interact with the user and make dynamic pages. It is an interpreted programming language with object-oriented capabilities.

* JavaScript makes up a crucial part of the structure of any website, along with HTML and CSS:

1. **HTML** forms the basic structure of the website. 
2. **CSS** is used for styling the websites.
3. **JavaScript** makes the website dynamic and allows you to add some animation.

### Client-Side JavaScript

* Client-side JavaScript is the most common form of the language. The script should be included in or referenced by an HTML document for the code to be interpreted by the browser.
* It means that a web page need not be a static HTML, but can include programs that interact with the user, control the browser, and dynamically create HTML content. The JavaScript client-side mechanism provides many advantages over traditional CGI server-side scripts. For example, you might use JavaScript to check if the user has entered a valid e-mail address in a form field. 
* The JavaScript code is executed when the user submits the form, and only if all the entries are valid, they would be submitted to the Web Server. JavaScript can be used to trap user-initiated events such as button clicks, link navigation, and other actions that the user initiates explicitly or implicitly.

### Advantages of JavaScript
* The merits of using JavaScript are: 
1. Less server interaction: You can validate user input before sending the page off to the server. This saves server traffic, which means less load on you server.
2. Immediate feedback to the visitors: They don't have to wait for a page
reload to see if they have forgotten to enter something.
3. Increased interactivity: You can create interfaces that react when the user
hovers over them with a mouse or activates them via the keyboard.
4. Richer interfaces: You can use JavaScript to include such items as drag-and drop components and sliders to give a Rich Interface to your site visitors.

### Limitations of JavaScript
* We cannot treat JavaScript as a full-fledged programming language. It lacks the
following important features:
1. Client-side JavaScript does not allow the reading or writing of files. This has
been kept for security reason.
2. JavaScript cannot be used for networking applications because there is no such
support available.
3. JavaScript doesn't have any multithreading or multiprocessor capabilities.
* Once again, JavaScript is a lightweight, interpreted programming language that
allows you to build interactivity into otherwise static HTML pages.

### Importance of JavaScript
* JavaScript is the most important language you need to learn as a frontend developer. It's a great first language for web developers to learn because:

1. Web apps are dynamic because of JavaScript.
2. When it comes to responsive design, JavaScript comes in handy.
3. For backend and server-side programming, JavaScript is one of the most effective languages.

### Role of JS in Web Development

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/e9d87bab-f574-41dc-b10a-4392851bdb04)

### Example of Dynamic Effects

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/93a4766e-3f77-421c-9cbb-c0d5e67f6a60)

* **There's nothing you can't do with JS.**
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/cda8c601-3fd4-46a8-ad2b-3f55c4d13bf8)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/37c8f49e-6717-40de-839b-b24313ed19ac)
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/982ea5b3-3aec-45a9-9902-0db4ad055dc5)

* Single quotes or Double quotes both works same.
* Semi colon is not compulsory but for a good practice, you should do it.

### JAVASCRIPT – SYNTAX

* JavaScript can be implemented using JavaScript statements that are placed within the <script>... </script> HTML tags in a web page.
* You can place the <script> tags, containing your JavaScript, anywhere within you web page, but it is normally recommended that you should keep it within the <head> tags.

```
<script ...>
 JavaScript code
</script>
```

* The script tag takes two important attributes:
1. **Language**: This attribute specifies what scripting language you are using. Typically, its value will be javascript. Although recent versions of HTML (and XHTML, its successor) have phased out the use of this attribute. 
2. **Type**: This attribute is what is now recommended to indicate the scripting language in use and its value should be set to "text/javascript". So your 
* JavaScript syntax will look as follows.

```
<script language="javascript" type="text/javascript">
 JavaScript code
</script>
```

* Difference between Document.Write & Console.Log = The main difference is that document. write() inserts text into the document (the webpage in the browser window); console. log() does not. The user cannot see what is logging to the console as that is another interface, separate from the HTML/CSS environment. document. write() Will REPLACE THE CURRENT DOCUMENT CONTENTS. While, console. log() Will ADD TEXT TO THE JS CONSOLE..

* document.write writes a string of text to a document stream opened by document.open() whereas[ console.log outputs a message to the browser's debugging console
* document.write modifies the DOM, but console.log does not read/ write/ modify/ update the DOM
 console.log works if the browser supports Web Workers API, but document.write does not have any dependency on it
* document.write writes to the document stream, calling document.write on a closed (loaded) document automatically calls document.open, which will clear the document  whereas console.log does not require any DOM operation document. write() Will REPLACE THE CURRENT DOCUMENT CONTENTS. While, console. log() Will ADD TEXT TO THE JS CONSOLE(chrome - right click - inspect - console where console.log data displayed & document.write data displayed on browser when we run it).
* console.log and document.write are both used in JavaScript for outputting information, but they have different purposes and behaviors.

* console.log is used for debugging and logging information to the browser's console. It is commonly used during development to output variable values, object properties, or messages for debugging purposes. The output is not visible on the actual webpage but can be viewed in the browser's developer tools.

* On the other hand, document.write is used to write content directly to the HTML document. It can be used to write directly to the webpage, but it's important to note that using document.write after the page has finished loading can overwrite the entire document, so it's not commonly used for dynamic content after the page has loaded.

* In summary, console.log is used for debugging and logging to the console, while document.write is used to write content directly to the HTML document.

* We call a function document.write which writes a string into our HTML document.

```
<html>
<body>
<script language="javascript" type="text/javascript">
<!--
 document.write ("Hello World!")
//-->
</script>
</body>
</html>
```
* **Output** = Hello World!

* **Whitespace and Line Breaks** * JavaScript ignores spaces, tabs, and newlines that appear in JavaScript programs. You can use spaces, tabs, and newlines freely in your program and you are free to format and indent your programs in a neat and consistent way that makes the code easy to read and understand.

* **Semicolons are Optional**
* Simple statements in JavaScript are generally followed by a semicolon character, just as they are in C, C++, and Java. JavaScript, however, allows you to omit this semicolon if each of your statements are placed on a separate line. For example, the following code could be written without semicolons.

```
<script language="javascript" type="text/javascript">
<!--
 var1 = 10
 var2 = 20
//-->
</script>
```
* But when formatted in a single line as follows, you must use semicolons:
```
<script language="javascript" type="text/javascript">
<!--
var1 = 10; var2 = 20;
//-->
</script>
```
* **Note**: It is a good programming practice to use semicolons

* **Case Sensitivity**
* JavaScript is a case-sensitive language. This means that the language keywords, variables, function names, and any other identifiers must always be typed with a consistent capitalization of letters. So the identifiers Time and TIME will convey different meanings in JavaScript.
* **NOTE**: Care should be taken while writing variable and function names in JavaScript.

* **Comments in JavaScript**
* JavaScript supports both C-style and C++-style comments. Thus:
1. Any text between a // and the end of a line is treated as a comment and is ignored by JavaScript.
2. Any text between the characters /* and */ is treated as a comment. This may span multiple lines
3. JavaScript also recognizes the HTML comment opening sequence <!--. JavaScript treats this as a single-line comment, just as it does the // comment.
4. The HTML comment closing sequence --> is not recognized by JavaScript so it should be written as //-->.
```
<script language="javascript" type="text/javascript">
<!--
// This is a comment. It is similar to comments in C++
/*
* This is a multiline comment in JavaScript
* It is very similar to comments in C Programming
*/
//-->
</script>
```

### JAVASCRIPT – ENABLING 

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/18a5605d-34af-42a3-8b5a-59eff684cea1)
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/1c820037-6cc7-49af-9224-09aa9246a031)

```
<html>
<body>
<script language="javascript" type="text/javascript">
<!--
document.write ("Hello World!")
//-->
</script>
<noscript>
 Sorry...JavaScript is needed to go ahead.
</noscript>
</body>
</html>
```
* Now, if the user's browser does not support JavaScript or JavaScript is not enabled, then the message from </noscript> will be displayed on the screen.

### JAVASCRIPT – PLACEMENT

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/4c5d1be5-10aa-490f-910d-182dc6865010)


### Variables
* Variables are containers for data.
* Like many other programming languages, JavaScript has variables. Variables can be thought of as named containers. You can place data into these containers and then refer to the data simply by naming the container.
* Storing a value in a variable is called variable initialization. You can do variable initialization at the time of variable creation or at a later point in time when you need that variable.


![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/d81b77e5-fd60-4866-a41f-b3ad3b9c8e75)

1. Null - x=null - Output = Null. Null means we know what value inside is Null value.
2. Undefined - y=Undefined - Output = Undefined. don't know what's inside.

* **Variable Rules**
1. Variable names are case sensitive; “a” & “A” is different.
2. Only letters, digits, underscore( _ ) and $ is allowed. (not even space)
3. Only a letter, underscore( _ ) or $ should be 1st character.
4. Reserved words cannot be variable names.

* **Cases*
1. **fullName**= We'll use this in JavaScript. CamelCase = If there is more than 1 word then all first letter of word will be capital except first word.
2. fullname 
3. full_name = Snake Case
4. full-name = Kebab Case
5. Fullname = Pascal Case

* **let, const & var**
1. **var** : Variable can be re-declared & updated. A global scope variable.
2. **let** : Variable cannot be re-declared but can be updated. A block scope variable.
3. **const** : Variable cannot be re-declared or updated. A block scope variable.

1. var = ```var age = 12; 
         var age = 15;
         var age = 18;``` It will allow multiple times and call the last one. (re-declared & updated)
2. let = ```let age = 12; 
         let age = 15;
         let age = 18;``` It will show error in code itself as red underlined as age is already declared.
*        let age = 12; 
         age = 15;
         age = 18; It will allow as it is cannot be re-declared but can be updated.
3. const = const = 15;
           const = 14;
           const = 19; It will shows error while running in browser as cannot be re-declared or updated. Prefer declare const keyword in capital.

* If i declared a variable as let a; then when we print a then it'll show undefined as output.
* Same way if i do const a; then it'll cause error as const should not be undefined.

### Data Types
* Primitive Datatypes : Number, String, Boolean, Undefined, Null, BigInt, Symbol

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/e34de364-c7c8-4795-b078-dfa21796ed42)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/05c16ebb-b560-4200-9242-472921dcb6d6)
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/71572fcd-738b-4dcf-a31a-27e0a468fc7e)

* Bigint = let a = bigint("123"); = Output = 123n -  So where there is bigint it'll show n at last.
* Symbol = let b = symbol("Hello!"); = Output = Symbol(Hello!)

* Non Primitive Datatypes : Objects Under that Arrays & Functions.
* Objects - Collection of values. key:value - name:Dhrupal

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/c54d4817-e0cd-45b5-8bb5-152ecc30bf8b)
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/c742a8f8-3e24-45e8-b7e7-636f29ca1553)
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/a84a4efb-96d7-4a9c-be8e-9d842440d6fb)
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/bf6fb14d-e3f5-4a28-a203-68c27c49920b)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/4153b43d-5ee8-4fdc-ba08-564693abeaf9)
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/dcfbadf5-9ff1-485b-8cab-4e57bd5fda57)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/147d5cf4-c78e-4977-b49c-e6c0670cc596)

* let = can update
* const = cannot update
* const object = key, can update

* **JavaScript Variable Scope**
* The scope of a variable is the region of your program in which it is defined. JavaScript variables have only two scopes.
1. **Global Variables**: A global variable has global scope which means it can be defined anywhere in your JavaScript code.
2. **Local Variables**: A local variable will be visible only within a function where it is defined. Function parameters are always local to that function.