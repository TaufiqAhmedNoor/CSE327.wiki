**Team documentation tool**

**Member**

**Shaifur Rahman Shawon**

**Taufiq Ahmed Noor**


**-------------------------------------------------------------------------------------------------------------**


Today we are talking about documentation tool. There are three question of documentation tool.



1.	What is documentation tool

2.	How to use documentation tool

3.	Why we should use documentation tool



Documentation tool is documenting of source code. Every programmer use documentation tool so that other programmer or developer use that document for 

understanding the program. Using this tool no other programmer should not read the full program. They just read the source code document for understand 

the program.


**For html document:**

HTML (HyperText Markup Language) is the most basic building block of the Web. It defines the meaning and structure of web content. Other technologies 

besides HTML are generally used to describe a web page's appearance/presentation (CSS) or functionality/behavior (JavaScript).

"HyperText" refers to links that connect web pages to one another, either within a single website or between websites. Links are a fundamental aspect of 

the Web. By uploading content to the Internet and linking it to pages created by other people, you become an active participant in the World Wide Web.


HTML uses "markup" to annotate text, images, and other content for display in a Web browser. HTML markup includes special "elements" such as <head>, 

<title>, <body>, <header>, <footer>, <article>, <section>, <p>, <div>, <span>, <img>, <aside>, <audio>, <canvas>, <datalist>, <details>, <embed>, <nav>, 

<output>, <progress>, <video> and many others.


Tags in HTML are case insensitive. That is, they can be written in uppercase, lowercase, or a mixture. Example <title> tag can be written as <Title>,

<TITLE> or in any other way

The articles below will help you learn more about HTML.

HTML Introduction

If you're new to Web development, be sure to read our HTML Basics article to learn what HTML is and how to use it.

HTML Tutorials

For articles about how to use HTML, as well as tutorials and complete examples, check out our HTML Learning Area.

HTML Reference

In our extensive HTML reference section, you'll find the details about every element and attribute in HTML.

We can do the documentation by creating comments around the tags so that if anyone forget about that tag they can simply recall it by looking the 

comment.





**For CSS document:**

MDCSS

If you’re searching for a simple, concise solution, mdcss could be the answer. Here’s an interactive demo. To add a section of documentation, write a CSS 

comment that starts with three dashes ---, like so:

/*---

title:   Primary Button

section: Buttons

---



Use this class for the primary call to action button.

Typically you'll want to use either a `<button>` or an `<a>` element



```example:html

<button class="btn btn--primary">Click</button>

<a href="#" class="btn btn--primary">Click Me</a>

```

*/

.btn--primary {

    text-transform: uppercase;

    font-weight: bold;

    background-color: yellow;

}

The contents of a section of documentation are parsed by Markdown and turned into HTML, which is quite nice! Additionally, the contents of a section may 

be automatically imported from another file, which is quite useful for more detailed explanations:

/*---

title:  Buttons

import: buttons.md

---*/

Each documentation object may contain a bunch of properties like title (of the current section), unique name, context, and a few others.

Knyle Style Sheets (KSS)

KSS is a documentation specification and style guide format. It attempts to provide a methodology for writing maintainable, documented CSS within a team. 

Most developers in my network use it due to its popularity, expressiveness, and simplicity.

The KSS format is human-readable and machine-parsable. Therefore, it is intended to help automate the creation of a living style guide.
 
Similar to JSDoc, in KSS, CSS components are described right in the source code as comments. Each KSS documentation block consists of three parts: a 

description of what the element does or looks like, a list of modifier classes or pseudo-classes and how they modify the element, and a reference to the 

element’s position in the style guide. Here’s how it looks:

// Primary Button

//

// Use this class for the primary call to action button.

// Typically you'll want to use either a `<button>` or an `<a>` element.

//

// Markup:

// <button class="btn btn--primary">Click Me</button>

// <a href="#" class="btn btn--primary">Click Me</a>

//

// Styleguide Components.Buttons.Primary

.btn--primary {

    padding: 10px 20px;

    text-transform: uppercase;

    font-weight: bold;

    bacgkround-color: yellow;

}

Benjamin Robertson describes in details his experience with kss-node, which is a Node.js implementation of KSS. Additionally, there are a bunch of 

generators that use the KSS notation to generate style guides from stylesheets. A popular option worth mentioning is the SC5 Style Generator. Moreover, 

their documenting syntax is extended with options to introduce wrapper markup, ignore parts of the stylesheet from being processed, and other nice-to-

have enhancements.


Other sometimes useful (but in my opinion mostly fancy) things are:

•	With the designer tool you can edit Sass, Less or PostCSS variables directly via the web interface.

•	There is a live preview of the styles on every device.

Who knows, they might be beneficial for some use-cases. Here’s an interactive demo of SC5.

Unlike the JavaScript world, where JSDoc is king, there are still a bunch of tools that don’t use the KSS conventions. Therefore, let’s explore two 

alternatives I know of, ranked based on popularity, recent updates and my subjective opinion.











**For JS document:**

ESDoc is a good documentation generator for JavaScript.

 

**Features**

•	Generates good documentation.

•	Measures documentation coverage.

•	Integrate test codes into documentation.

•	Integrate manual into documentation.

•	Parse ECMAScript proposals.

•	Add custom features by plugin architecture

•	ESDoc Hosting Service

Users

•	ESDoc (self-hosting 😄)

•	RxJS

•	Sketch API

And more.

Quick Start

# move to a your project directory

cd your-project/



**# install ESDoc and standard plugin**

npm install esdoc esdoc-standard-plugin



**# write a configuration file.**

echo '{

  "source": "./src",

  "destination": "./docs",

  "plugins": [{"name": "esdoc-standard-plugin"}]

}' > .esdoc.json



# run ESDoc

./node_modules/.bin/esdoc



# see a documentation

open ./docs/index.html

**License**

**MIT**

**Author**

**Ryo Maruyama@h13i32maru**



For PHP document:

