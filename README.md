# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

* A technical definition ("According to MDN, a function is...").
* An explanation of the concept with an analogy ("You can think of a function a ...")
* An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
* An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

## Response

### Function

A function is a block of reusable code that we can call upon at anytime after it has been defined. 

In other words, we could say a function is similar to a template for a message of any kind, lets use a wedding invitation in this example. If I wanted to invite 50 people to my wedding, I would write a template of the message I want to send to everyone, and then I would fill each invitation with all the different names of my invitees. As a result of this I will have 50 different wedding invitations with a same main content, but different names for each one.


This is how a function would look in JavaScript:

```js
// This is the name of the function  and parameters
const getInitials = (firstName, lastName) => {
    // This is the body of the function

    // It returns the first character of firstName and lastName AKA the initials
    return firstName[0] + lastName[0];
}

// In order to call this function we would use () after the name of the function, like this:
getInitials('Jose', 'Troncoso') // Output would be JT
```

In the example above we have a function called `getInitials`, it takes two parameters called `firstName` and `lastName`, after that we used arrow syntax `=>` to signal the start of the body of our function or code block. Inside this code block we have our return statement that starts with the word `return`, everything that's on this line of code will be the output of the function. The last line of code shows how we would invoke this function using parenthesis after the name of the function `getInitials()`. 
