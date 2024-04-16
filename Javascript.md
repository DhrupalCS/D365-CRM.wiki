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

### There's nothing you can't do with JS.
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
