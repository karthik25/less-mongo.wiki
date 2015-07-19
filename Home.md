# Introduction

Welcome to the less.mongo wiki! Here I am going to be presenting a really simple tutorial on how to get started with less.mongo. The `README.md` also provides some information on getting started. But in this wiki I am hoping to provide the same information much more comprehensively, with examples! So, lets get started!

To begin with, before you can use less.mongo, you first need to download it to an appropriate location. For the sake of simplicity, lets assume you have mongo installed in `c:\mongodb\bin`. So create a folder called `less.mongo` within the **bin** folder and download the less.mongo.js to this folder. With this step you are ready to start using less.mongo! The first step is to pass the file name to the `mongo` exe using the `--shell` command line argument as shown below:

```bash
c:\mongodb\bin> mongo --shell less.mongo\less.mongo.js
```

Once you press enter, the script is loaded and you get to see the default mongo prompt.

## Resources

* [Employee.json](https://github.com/karthik25/less-mongo/blob/master/resources/employees.json) file used throughout the wiki
