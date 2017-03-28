Throughout the junior phase of the 22nd installation of Hack Reactor Remote, students posted all sorts of helpful resources on the only sharing device available to them: Slack. Slack is wonderful for communicating with colleagues and organizing people, but a miserable replacement for any sort of information library. Slack saves only the most recent hundred posts, and provides no means for categorizing any of them, besides initiating a new thread for a particular topic. 

HackSource is the place for storing, prioritizing and categorizing resources useful to any Hack Reactor student.

### Contributing
Users can post new resources by simply providing a link and selecting the germane category from a dropdown list. Thanks to the good people at OpenGraph, the resource appears in the virtual catalog as an information-rich object, with a title, thumbnail image and summary. Alternatively, users can provide this information themselves. 

In addition to the handful of broad categories distributing the HackSource library, custom tags can be provided for each resource a user posts.

### Storing
All resources and users live in a database designed with PostgreSQL and Sequelize. 

### Prioritizing
Each resource can be promoted.

### Categorizing
The virtual catalog can be navigated a number of ways: by date added, by crowd sourced popularity, by tag, by category, and finally by searching with an algorithm developed especially for HackSource.

And while the library is open to the whole internet, only users with github accounts can make any sort of contribution to the library or to any resource's popularity.

To accomplish the above objectives, a suite of Angular directives were developed.  Each directive has its own controller. Many of these controllers use factory functions. All factories live in the services file. Each directive has its own folder, which comes with instructions describing much of the information provided here in the wiki.

## [[Adding Resources|Adding Resources]]

## [[Card Lists|Card Lists]]

## [[Category Links|Category Links]]

## [[Login|Login]]

## [[Signup|Signup]]

## [[Search|Search]]

## [[Tags | Tags]]

## [[Vote|Vote]]

