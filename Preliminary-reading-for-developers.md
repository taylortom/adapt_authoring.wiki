First of all, welcome to the world Adapt authoring tool development! This page is intended to be a bit of a springboard to help give you a head-start when it comes to development. See it as a preliminary reading list if you will; by no means mandatory, but highly recommended.

## Project history
To get a good understanding of where the project is now (and where it's going), it's a good idea to start at the beginning!  You can find a lot of early articles in our [documentation archive on GitHub](https://github.com/adaptlearning/documentation): from transcriptions of discussions to MVP specifications to UI designs.

This should give you a bit of insight into some of the early decision-making in the project.

## What you need to know

### Workflow
In addition to the tech listed below in the [code section](#Code), there are a few other tools that we use on a daily basis to make everyone's lives easier. 

#### The command line
It probably goes without saying that you'll need to get your hands dirty at the command line at some point. Don't worry if you're completely new to this, we've written [a page to get you started](https://github.com/taylortom/adapt_authoring/wiki/Just-Enough-Command-Line-for-Installing).

#### Git
We love git and GitHub, and entrust all of the Adapt project's source code to them. If you're looking to develop code for the authoring tool (or any other part of the project for that matter) then we recommend a good working knowledge of the git workflow. The most important actions are:
- Syncing changes (commit, push, pull, fetch)
- Branching/merging (and conflict resolving)
- Submitting pull requests

It's completely up to you how you use git; for some of us the command line is the only way, others prefer a GUI (check out [SourceTree](https://www.sourcetreeapp.com/) for an excellent --and *free*-- cross-platform option).

#### MongoDB manipulation
If you want to work on the back-end, you'll need to be able to access the database *outside* of the application. You can either do this using the [Mongo shell](https://docs.mongodb.com/manual/mongo/)
(shell/Robomongo)

### Code
Hopefully none of the frameworks we've chosen will surprise you; we've gone for solid industry standards because we know that they work, and the likelihood is you've already come across a few of them already.

#### Back-end
The following frameworks underpin the authoring tool, so any familiarisation before diving into code will stand you in good stead.
- **JavaScript**
- [Node.js](https://nodejs.org/en/)
- Workflow control with [Async](https://github.com/caolan/async)
- [Express](http://expressjs.com/) to give us HTTP server super-powers
- [MongoDB](https://www.mongodb.com/) for the data

#### Front-end
We made the decision early on to adopt the same frameworks and libraries that we [chose to use for the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Contributing-code#what-skills-do-i-need) because a) we think they're awesome, and b) it meant that developers didn't need to learn a whole new set of APIs if transitioning between work streams. And more developers == more code!

We recommend you have a good grounding in the following before attempting and serious front-end development for the authoring tool:
- **JavaScript**
- HTML
- HTML templating with [Handlebars](http://handlebarsjs.com/)
- CSS (preprocessed with [LESS](http://lesscss.org/))
- [Backbone](http://backbonejs.org/) and [Underscore](http://underscorejs.org/) for structure