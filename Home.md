# Description ( Wiki under construction ⚠️ )

## Introduction

**OU Notes** is an application to **[Upload, Download, Upvote, Downvote, Report]** Documents. 

Each document may contain Notes, Previous Question Papers, Syllabus and links to helpful resources.

These documents are further organized into subjects offered by my university 📘👨‍🎓

### Why my university ?

Well.. let's take an example of a subject called **Database Management Systems**. Your university might call it _Management Database Systems_ or some other university might call it _System Databases_ , in fact IT (Information Technology) students from my university have the exact same subject named _Database Systems_ . 

So you get it, there's a bunch of names so to decrease this complexity we zeroed in on only one university for now.

### Do we intend to expand to other universities?
Ofcourse ! this is the whole reason we are open-source. Let's all get together and make an application for every university on the planet !
Can't wait to see your contribution.

**Page Contents**

 * [Pre-Requisites](#pre-requisites--ie-what-you-need-to-know-to-contribute-)
 * [Components](##components-of-the-application)
 * [Download Links](#download-links)

### Pre-Requisites ( i.e what you need to know to contribute )

####  Flutter

   This one is obvious.

####  Stacked Architecture

   This is the architecture we used to build the application. 

   Don't panic if you haven't heard this, just go through [this playlist on YouTube](https://www.youtube.com/watch?v=DO8le1W_HqQ&list=PLdTodMosi-BwM4XkagNwe4KADOMWQS5X-) and you're good to go

####  JavaScript ( optional )

   The Firebase Cloud Functions part of the application uses JavaScript.

## Components of the application 

![OU Notes Component Diagram](https://user-images.githubusercontent.com/47276307/112745804-a89c9f80-8fc8-11eb-898a-bc74e8fb11ea.png)

####  Firebase Database

   All the data of the application is stored in the Firebase Database. The database design is what you see in the image here.

![Firebase Iteration](https://user-images.githubusercontent.com/47276307/112745991-c9b1c000-8fc9-11eb-887e-712319842a6d.PNG)


Now the real database design looks like this

![firebase structure db](https://user-images.githubusercontent.com/47276307/112746183-f5817580-8fca-11eb-9688-9d732fadc0ec.png)

The top-level collections
- Notes
- Question Papers
- Syllabus
- Links

All are used to store **temporary documents**. So replace these collections with the **temp** collection you see in the DB design diagram above, this was a last minute decision.

##### What are **temporary documents** ?

We'll get back to this later, but when a user uploads a document it is considered a **temporary document** and as soon as the document is verified by the admins it becomes a **verified document**
 
####  Firebase Storage

There's nothing much to say here. When a user uploads a document, the actual file is uploaded to the Firebase Storage and all the meta-data related to the file ( name, subject, uploader etc.) are stored in the Firebase Database. Pretty obvious.

####  Google Drive Storage

Once the admins verify the document and its state changes to a **verified document**, the admins upload it to Google Drive.

![Google Drive OU Notes](https://user-images.githubusercontent.com/47276307/112746409-3f1e9000-8fcc-11eb-910e-7dbc048cb950.PNG)

####  Firebase Cloud Functions

The textbook definition is :

> Cloud Functions for Firebase is a serverless framework that lets you automatically run backend code in response to events triggered by Firebase features

This basically means we can run a function on one of Google's servers whenever an **event** is triggered. This **event** in our case is an admin uploading a document of a particular subject.

When this event is triggered, Google gives us access to the information of the document changed in the database. Now, we can use this to determine its subject and accordingly retrieve data about which semesters and branches this subject is present. Based on this data we send out a notification to all the users in that particular semester and branch. For example **Programming in C++** is a subject for Semester 1 and CSE Branch students, so the notification would only received by those students.

## Download Links

<a href="https://play.google.com/store/apps/details?id=com.notes.ounotes"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" width="200"></img></a>

## Setup and Configuration

coming soon.. ( i only have 2 hands you see )
