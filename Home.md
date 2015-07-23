Welcome to the less.mongo wiki! Here I am going to be presenting a really simple tutorial on how to get started with less.mongo. The `README.md` also provides some information on getting started. But in this wiki I am hoping to provide the same information much more comprehensively, with examples! So, lets get started!

To begin with, before you can use less.mongo, you first need to download it to an appropriate location. For the sake of simplicity, lets assume you have mongo installed in `c:\mongodb\bin`. So create a folder called `less.mongo` within the **bin** folder and download the less.mongo.js to this folder. With this step you are ready to start using less.mongo! The first step is to pass the file name to the `mongo` exe using the `--shell` command line argument as shown below:

```bash
c:\mongodb\bin> mongo --shell less.mongo\less.mongo.js
```

Once you press enter, the script is loaded and you get to see the default mongo prompt.

## Sections

* [Getting Started](#getting-started)
* [Core Api Functions](#core-api-functions)
* [Helpers for specialized functions](#helpers-for-specialized-functions)
* [Iterables](#iterables)

## Getting Started

To get started, lets import the `employees.json` ([resources](#resources)) in to an existing mongo database or create a new one. To import this file in to a collection called `employees` do the following:

```bash
c:\mongodb\bin> mongoimport --db testdb --collection employees --type json --file less.mongo\resources\employees.json
```

Once this is done, make sure it did import right, after starting the shell and selecting the appropriate db.

```jscript
> db.employees.find({ })
```

If you see 5 entries being returned, you are ready to use this collection as the basis for this tutorial.

## Core Api functions

To begin with enter the following to print the version of `less.mongo` currently in use

```jscript
> less()
```

Typing the following also prints the same information

```jscript
> less.version()
```

Now that you have tried out the most basic functionality available, lets move on to functions that are more useful! To get a list of all the collections in the current db, type the following

```jscript
> less.listCollections()
```

You can also use the short form to do the same

```jscript
> less.c()
```

The `listCollections` or `c` function also takes in a `regex` parameter to filter the collection names returned. For example the following would list the `employees` collection you recently imported and other collections matching the regex (if any).

```jscript
> less.c(/emp/)
```

By default, when you launch the mongo shell you just see a `>` as the prompt. But that's not extremely helpful. So, doing the following changes the prompt to the current db name followed by the '>' symbol.

```jscript
> less.prompt()
```

## Helpers for specialized functions

Lets now move on to much more useful functions. The first one is to get some information about the document that has the maximum size. Note that this function could be called on a collection or query. Given below are examples of how to use and the corresponding results.

```jscript
lessdb> db.employees.getMaxDocStats()
{ "maxSize" : "0.5 kB", "maxDocId" : ObjectId("55a32fbc4f7dd415003a785b") }
lessdb> db.employees.find({"emp_id":2}).getMaxDocStats()
{ "maxSize" : "0.4 kB", "maxDocId" : ObjectId("55aadea74f7dd415003a785c") }
```

Next function that deals with the size of documents is the `getDocsAboveThreshold` function. This takes in a single parameter - `threshold` which is supposed to specify the size in *bytes* above which documents should be considered. Here is how you could call it on a collection.

```jscript
lessdb> var result = db.employees.getDocsAboveThreshold(500)
```

`result` now contains an object that has a combination of useful properties and functions. For example, the following would return the documents above the size of 500 bytes.

```jscript
lessdb> result.items
[
        {
                "document_id" : ObjectId("55a32fbc4f7dd415003a785b"),
                "document_size" : 537
        }
]
```

You can also make use of functions like `max`, `min' and `count`. In this case both `max` and `min` would return the same result.

```jscript
lessdb> result.max()
{
        "document_id" : ObjectId("55a32fbc4f7dd415003a785b"),
        "document_size" : 537
}
```

You can also make use of the `collectionStats` utility to find out some basic information about all the collections in the current db. Here is how you could call it.

```jscript
lessdb> db.collectionStats()
```

The next utility we are going to look at is the `set` utility. To update value(s) in mongo, you need to use `$set`. If you don't or just forget, the entire record is going to be overwritten. To avoid this less.mongo contains a wrapper called set. When you use this wrapper the update call is always wrapped with the `$set` modifier. Here is how you could use it:

```jscript
> db.collection.set({ }, {"someField": "someValue"})
```

Next function/utility is interesting. Its the `schema` function. This can be used to infer the schema of a collection. There are 2 ways by which you could use this function. First, is by calling without any parameters. 

```jscript
lessdb> db.employees.schema()
```

Here is the output for this

```jscript
{
       "_id" : "ObjectId",
       "emp_id" : "number",
       "first_name" : "string",
       "last_name" : "string",
       "address" : "object",
       "departments" : "Array",
       "inactive" : null,
       "email_address" : "string",
       "reports_to" : "object",
       "references" : "Array"
}
```

If you notice, fields like `address`, `reports_to` are identified as `object`. To examine them further, you have pass in an `options` object that has the `recurse` property set to `true`, as shown below:

```jscript
lessdb> db.employees.schema({ recurse: true })
```

With the recurse property set, given below is the output you could expect.

```jscript
{
        "_id" : "ObjectId",
        "emp_id" : "number",
        "first_name" : "string",
        "last_name" : "string",
        "address" : {
                "address_line1" : "string",
                "address_line2" : "string",
                "city" : "string",
                "state" : "string",
                "zip_code" : "string"
        },
        "departments" : [
                {
                        "dept_name" : "string",
                        "duration" : "string"
                }
        ],
        "inactive" : null,
        "email_address" : "string",
        "reports_to" : {
                "emp_id" : "number",
                "designation" : "string"
        },
        "references" : [
                "string"
        ]
}
```

By default, the `schema` function uses `findOne` to identify a row to come up with a schema. But you can also pass an additional property in the settings object to pin-point a certain row to look at, like this:

```jscript
lessdb> db.employees.schema({ recurse: true, query: { "emp_id" : 1 })
```

For your reference here is an `options` object in its entirety.

```jscript
{
    /* any valid mongo query */
    query: {},
    /* any valid mongo field list */
    fields: {},
    /* identify the schema for nested object too, valid values are true | false */
    recurse: true
}
```

The next utility you are going to see is the `findInArray` utility. At this point, even though you can filter on an array field, you get to see the entire results being returned and not just the array entries. This function is there to help you achieve that! Here is you have you would call it.

```jscript
> db.collection.findInArray(options)
```

Possible values for options include - tQuery (top-level query), tFields (top-level fields), aFieldName (the array field name) and aLimiter (the filter to be applied for the array entries). At this point the key/value pairs cannot be complex and can only be simple equalities, performed using ===

```jscript
{
    /* top level query to limit documents */
    tQuery: {},
    /* top level field limiter, should include the array being filtered (obviously!) */
    tFields: {},
    /* Name of array field that you wish to filter further */
    aFieldName: 'someArrayField',
    /* Filter for the entries in the array, an exact match or a regex */
    /*            and its treated as a list of "or" conditions */
    aLimiter: { "someField": "someValue", "someOtherField": /regex/ },
    /* A way to identify the parent element, it could be a field name */
    /*       or a function that takes in a document and returns an object */
    parentIdentifier: "_id"
}
```

Lets start with an example to make it easier to understand. 

```jscript
lessdb> db.employees.findInArray({aFieldName:'departments', aLimiter: {"dept_name":/Eng/}, parentIdentifier: "emp_id"})
```

With the above query I am trying to find all the matching array documents within the `departments` field, where the `dept_name` field matches the regex value passed - `/Eng/`. Also in order to identify the parent document, I have passed in a string that identifies the `emp_id` field. Here is the output you could expect.

```jscript
[
        {
                "dept_name" : "Engineering",
                "duration" : "2009-2010",
                "p__id" : {
                        "emp_id" : 1
                }
        },
        {
                "dept_name" : "Engineering",
                "duration" : "2011-2015",
                "p__id" : {
                        "emp_id" : 3
                }
        },
        {
                "dept_name" : "Engineering",
                "duration" : "2011-2012",
                "p__id" : {
                        "emp_id" : 4
                }
        }
]
```

## Iterables

This section contains information about functions that does not just return all the results at once, but does them in parts. All these functions are highly configurable with a number of properties. Let me begin with a variation of a function that you already read about - `findInArray2`. As the name suggests, behind the scenes this function just utilizes the `findInArray` function explained earlier. But, in addition to the settings available you also have another setting called the `defaultCount`. To explain further, let me just get back to the `findInArray` example. If you look at the sample output at the end of the previous section, you will see that you got back 3 results. 

What if you just wanted to look at the first 2 result before moving on to the next result. Here is how you could do it.

```jscript
lessdb> db.employees.findInArray2({aFieldName:'departments', aLimiter: {"dept_name":/Eng/}, parentIdentifier: "emp_id", defaultCount: 2})
```

Here is the result after the function is changed to findInArray2, with a `defaultCount` property being set.

```jscript
[
        {
                "dept_name" : "Engineering",
                "duration" : "2009-2010",
                "p__id" : {
                        "emp_id" : 1
                }
        },
        {
                "dept_name" : "Engineering",
                "duration" : "2011-2015",
                "p__id" : {
                        "emp_id" : 3
                }
        }
]
```

In order to see the remaining 1 result, you have to type the following:

```jscript
lessdb> it()
```

With this step, you get to see the following, the remaining 1 entry

```jscript
[
        {
                "dept_name" : "Engineering",
                "duration" : "2011-2012",
                "p__id" : {
                        "emp_id" : 4
                }
        }
]
```

If you enter `it()` again, here is what you see.

```bash
iterator exhausted
```

This implies all the result have been displayed and there is nothing more to see. Note that by default, `10` items are displayed. But in this case, since the sample collection does not have that many documents, I chose to go with 2!

## Resources

* [Employee.json](https://github.com/karthik25/less-mongo/blob/master/resources/employees.json) file used throughout the wiki
