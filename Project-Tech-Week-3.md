## Updated Job Story
_Old Job Story:_  
When I am looking for new matches on a dating app, I want to see their favourite auditory or visual art, so I can find people with similar creative interests.  

_Updated Job Story:_  
When I am using my favourite dating app and looking for new matches, I want to see someone's favourite auditory or visual art, so I can find new people with similar creative interests and connect with them on a different, deeper basis than just looks.

## Technical Research
### EJS vs Handlebars
#### EJS
[EJS](https://ejs.co/) templating allows you to write plain JavaScript in HTML formats, meaning you don't have to learn a new syntax to get started with EJS. EJS uses Includes allowing the user to separate different parts of the whole application. EJS expressions generally start with `<%` and end with `%>`.

#### Handlebars
[Handlebars](https://handlebarsjs.com/guide/) is a slightly more popular templating language. An example of Handlebars' embedded expressions looks like `<p>{{firstname}} {{lastname}}</p>`. The expressions get replaced by a data object. Handlebars allows code reuse (like EJS' Includes) with Partials.

#### My choice
EJS' way of just writing plain JavaScript straight into the HTML page really intrigued me and became the main reason why I chose for EJS over Handlebars. Because this project is relatively fast-paced, I hope not having to learn a new syntax will speed up the process of realising my feature.

### EJS file structure
[scotch.io](https://scotch.io/tutorials/use-ejs-to-template-your-node-application) suggests the following file structure:
```
- views
----- partials
---------- footer.ejs
---------- head.ejs
---------- header.ejs
----- pages
---------- index.ejs
---------- about.ejs
- package.json
- server.js
```
I will follow this basic structure and see if I need to modify anything according to project needs.

### Useful & relevant NPM packages
#### Multer
[Multer](https://www.npmjs.com/package/multer) is useful for handling multipart/form-data (file uploads).
#### Bodyparser
[Bodyparser](https://www.npmjs.com/package/body-parser) is middleware for parsing request bodies.
#### Formidable
[Formidable](https://www.npmjs.com/package/formidable) is parses form data, including file uploads.
#### Slick Carousel
[Slick Carousel](https://www.npmjs.com/package/slick-carousel) is used for creating carousels.
#### Swing
[Swing](https://www.npmjs.com/package/swing) recreates the tinder-like swiping interaction.


<details><summary>Sources</summary>

Eernisse, M. (n.d.). Embedded JavaScript templating. Retrieved May 17, 2020, from https://ejs.co/  
Katz, Y. (n.d.). Handlebars. Retrieved May 17, 2020, from https://handlebarsjs.com/  
Use EJS to Template Your Node Application. (2014, July 31). Retrieved May 17, 2020, from https://scotch.io/tutorials/use-ejs-to-template-your-node-application

</details>
