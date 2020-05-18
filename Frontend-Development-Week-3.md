## Code Plan
In the wiki page for [Week 2 of Project Tech](https://github.com/SjorsWijsman/project-tech/wiki/Project-Tech-Week-2) I illustrated a basic wireflow and a HTML breakdown of how I expect my feature will look. In [Week 3](https://github.com/SjorsWijsman/project-tech/wiki/Project-Tech-Week-3) I updated my Job Story and did some technical research, finding some interesting NPM packages and making a choice between EJS and Handlebars _(spoiler: I chose EJS)._ 

## Progressive Disclosure
### What is Progressive Disclosure?
In short: Progressive Disclose is a design pattern that distributes information and possible actions between multiple screens instead of displaying everything in a single view. This makes it easier for the user to parse all the possibilities and information, making the application effortless to use and understand. Progressive Disclosure is achieved by only displaying essential parts of an application and hiding secondary tasks on a different screen. Implementing this properly means new users will have an easier time navigating the applications while experienced users have unhindered access to all functionalities. In contrast, applications like Photoshop are notoriously hard to learn for new users as it attempts to show as much information at once, allowing easy access to the full spectrum of functionality specifically for experienced users.

### Steps to Progressive Disclosure
#### 1: Prioritisation
The first step is knowing what to hide and what to show. It's important to know your users before making this decision. 

#### 2: Discoverability
Make sure your users know where to find what they're looking for. Progressive Disclosure will hinder your users if it's not clear where they can find specific functionalities.

#### 3: What to avoid
Avoid implementing too many layers of Progressive Disclosure. Having multiple layers of Progressive Disclosure will make it harder for users to find the functionality or information they're looking for. Additionally, it will hinder experienced users who know where to look but have to navigate through multiple screens or menu's to get there.

<details><summary>Sources</summary>

Interaction Design Foundation. (n.d.). What is Progressive Disclosure? Retrieved May 18, 2020, from https://www.interaction-design.org/literature/topics/progressive-disclosure  
Babich, N. (2019, August 6). Progressive Disclosure: Simplifying the Complexity. Retrieved May 18, 2020, from https://www.shopify.com/partners/blog/progressive-disclosure

</details>

## Exercise: Mouse Trail
_From: https://eloquentjavascript.net/15_event.html#i_NOgRH0Y9st_
```
let elementID = 0;

document.body.onmousemove = placeDiv;

// Create trail object
function trailObject(totalTime, id) {
  let time = totalTime;
  let hueStep = 360 / totalTime;
  let hue = 0;

  // Start interval
  let timer = setInterval(countdown, 100);
  function countdown() {
    // Remove element
    if (time <= 0) {
      document.getElementById(id).remove()
      clearInterval(timer)
    }
    // Count down & animate element
    else {
      time -= 1;
      document.getElementById(id).style.background = "hsl(" + hue + ",100%,50%)";
      hue += hueStep;
    }
  }
}

// Place element
function placeDiv(e) {
  let element = document.createElement('div');
  element.id = elementID;
  element.classList.add('trail');
  element.style.left = e.clientX + "px";
  element.style.top = e.clientY + "px";
  document.body.appendChild(element);

  trailObject(10, elementID);

  elementID += 1;
}
```
