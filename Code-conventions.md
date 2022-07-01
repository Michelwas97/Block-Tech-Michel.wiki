# Code conventions :clipboard:
For this project I use coding languages such as HTML, CSS and Javascript. For each language I learned a set of conventions. These coding conventions are either enforced with the help of my linter ESLint and formatter Prettier.
## General HTML conventions
When adding child elements to parent elements these child elements need to be on the next row and needs to have atleast 1 tab or 4 spaces of indentation after the starting line of the parent element.
```
<section class="student-profile-container">
    <div class="profileimg-container">
        <img
            src="/public/images/profile/<%= student.profilepic %>"
            alt="student"
        />
    </div>
    <div class="student-profile-content">
        <h2><%= student.firstname + ' ' + student.lastname %></h2>
        <div>
            <ul>
                <li>Education: <%= student.education %></li>
                <li>Liked: <%= student.liked %></li>
            </ul>
            <form id="update" action="/update" method="post">
                <button class="btn" name="unlike" type="submit" value="<%= student._id %>">Unlike</button>
            </form>
        </div>
    </div>
</section>
```
## General CSS convention
When working on a new project I always implement the same reset css. I learned about this reset css because of my classmate Maijla Ikiz. The reset is implemented like this:
```
/* =============================================================================
  #RESET
============================================================================= */
/* http://meyerweb.com/eric/tools/css/reset/
   v2.0 | 20110126
   License: none (public domain)
*/
a,abbr,acronym,address,applet,article,aside,audio,b,big,blockquote,body,canvas,caption,center,cite,code,dd,del,details,dfn,div,dl,dt,em,embed,fieldset,figcaption,figure,footer,form,h1,h2,h3,h4,h5,h6,header,hgroup,html,i,iframe,img,ins,kbd,label,legend,li,mark,menu,nav,object,ol,output,p,pre,q,ruby,s,samp,section,small,span,strike,strong,sub,summary,sup,table,tbody,td,tfoot,th,thead,time,tr,tt,u,ul,var,video{margin:0;padding:0;border:0}article,aside,details,figcaption,figure,footer,header,hgroup,menu,nav,section{display:block}body{line-height:1}ol,ul{list-style:none}blockquote,q{quotes:none}blockquote:after,blockquote:before,q:after,q:before{content:'';content:none}table{border-collapse:collapse;border-spacing:0;margin:0 0 1em}


/* =============================================================================
  #TOOLS
============================================================================= */
html { -webkit-box-sizing: border-box; -moz-box-sizing: border-box; box-sizing: border-box; }
*, *:before, *:after { -webkit-box-sizing: inherit; -moz-box-sizing: inherit; box-sizing: inherit; }
```
As for structuring of css I personally like to cluster specific types of attributes together, so when using spacing css they stay  together, font css stay together and display flex and its attributes stay together like so:
```
.drop-zone {
    max-width: 100%;
    height: 200px;
    padding: 25px;
    margin-bottom: 25px;

    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: space-between;
    text-align: center;

    font-family: 'Quicksand', sans-serif;
    font-weight: 500;
    font-size: 20px;
    color: #009578;

    cursor: pointer;

    border: 4px dashed #009578;
    border-radius: 10px;

    visibility: hidden;

    transition: 0.2s ease-in-out;
}
```
## General Javascript convention
Since course Tech I learned about ES6 and it's wonderful arrow function so I updated this convention to the es6 way. So when coding in development I always make sure my code is readable and easy to maintain by using expanded syntax and do not use any vague terms in naming functions and variables. The es6 principles are followed by the [MDN guidelines](https://developer.mozilla.org/en-US/docs/MDN/Guidelines/Code_guidelines/JavaScript).
Do this.
```
const example = () => {
    console.log(`Hello world!`);
}
```
Don't do this.
```
const example=()=>{console.log(`Hello world!`);}
```
What is also new is the above seen backticks, backticks allow developers to insert variables in a quicker and more readable way like so:
```
const example = () => {
    console.log(`Hello world! Also hello ${user.name}`);
}
```
The data from the get response will implement the name of the user in the console log, this way strings dont have to be broken up anymore.
However, here are a few other specific rulesets I keep in mind when I am coding:

* Put comments on seperate lines before the code they are referring to, they are also english
* No spaces after opening brackets — (element) and not ( element )
* End all statements with a semicolon — ;
* When declaring variables, use const and let
* When declaring variables, use clear variable and easy to understand names
* Coding will be done in english like backend structure is english but takes dutch names