There are two main functions that you need to know about to use TabTalk.

# `TabTalk.setCallback( function )`
Sets the callback for when we receive a message from another tab. The callback function takes one argument, which is a message object containing: 
* timestamp: the timestamp it was sent at
* from: a random identifier for the tab it came from 
* message: the data from the tab

**Example:**

    TabTalk.setCallback(function(data) {
        console.log("Message from " + data.from + " at " + (new Date(data.timestamp)).toDateString());
        console.log("  " + data.message);
    });

___

# `TabTalk.talk( data )`
Send a message to other tabs (and self, if configured to). This data can be anything, an array, an object, a string, etc. You may need to re-cast integers and specific information like that. The inbuilt alias function is `Talk(data)`

**Example 1: send basic text**

    TabTalk.talk("Hello World!");

**Example 2: send array**

    var exampleArray = [1, 5, 66, 29];
    TabTalk.talk(exampleArray);

**Example 3: send object**
(Please note, only as of 1.1.0 can you also pass on functions) 

    var example = {};
    example.test = "hello";
    example.datArrayTho = [1, 2, 3];
    example.functionExample = function() { 
        console.log("Oh hey there!");
    };
    TabTalk.talk(example);

