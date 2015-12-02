### Contents:
1. [Environment Setup](#subpages)
1. [Test](#subpages)

# Diary API Tutorial



### Installing dependencies

Before diving into the uoa-diary-api you should setup your environment, which is explained in this section.

#### Install Node.js
Node.js is a JavaScript runtime that ships with the package manager npm, which we will be using to install JavaScript dependencies. You can install Node.js from https://nodejs.org/download/. Once Node.js is installed you should be able to access node and npm from the terminal:

```bash
C:\Users\user>node -h
Usage: node [options] [ -e script | script.js ] [arguments]
...
```

```bash
C:\Users\user>npm
Usage: npm <command>
...
```
#### Install GitHub Desktop
You can download GitHub Desktop from https://desktop.github.com/. If you are using Windows, once installed you will need to add git.exe to your path. If using a Mac skip to testing if the git shell works below.

git.exe is located on the following path: C:\Users\{user name}\AppData\Local\GitHub\PortableGit_{random chars}\bin This path differs based on your user name and the name of the PortableGit folder.

1. Search for environment variables using the system search
2. Click _Edit the system environment variables_
3. Under _System Varaibles_, double click _Path_.
4. Append the git.exe path to _Variable value_. Make sure to add a semi colon before the git.exe path.

You should now be able to run the git shell from the command line:

```bash
C:\Users\user>git
usage: git [--version] [--help] [-C <path>] [-c name=value]
...
```

#### Clone project
Clone the uoa-diary-api-examples repository that is stored on GitHub using GitHub for Windows, or the terminal:

```bash
git clone https://github.com/UoA-CompSci/uoa-diary-api-examples.git
```


#### Install WebStorm
Throughout this tutorial we will be using [WebStorm](https://www.jetbrains.com/webstorm/), a JavaScript IDE because it enables you to run and debug web applications easily. It is free for students; to get your student licence visit this page https://www.jetbrains.com/student/. To download WebStorm visit this page https://www.jetbrains.com/webstorm/.

Once you have downloaded and installed WebStorm, you will need to install the Jetbrains IDE Support plugin for Google Chrome. Install it from [here](https://chrome.google.com/webstore/detail/jetbrains-ide-support/hmhgeddbohgjknpmjagkdomcpobmllji?hl=en).

## 6. Fork and clone uoa-diary-api-examples

We are now going to fork the uoa-diary-api-examples project so that you can make changes to it and commit them back to your own project if you wish.

1. Navigate to the following GitHub project: github.com/jdddog/uoa-diary-api-examples
2. Click Fork (top right corner of the screen)
3. Click Clone in Desktop
4. Choose a folder to clone the project and click OK. You should now see uoa-diary-api-examples in the list of projects to the left.

## 7. Open uoa-diary-examples in WebStorm.
To open a project in WebStorm, click File -> Open and open the root folder of your project, in this case uoa-diary-api-examples.

## 8. 