@Patrick, thanks for your presentation just now. That was a very clear explanation of the try / except best practices!
Can you add the examples below here (and remove this message of me to you?). In case it's useful, this is what I wrote in the meeting notes:
With the class keyword you define a new class
So you define a FileNotFound(Exception) which inherits all features of the existing class Exception

Goal: localize errors to the specific task at hand

We want a specific error
We want the code to raise the error close to where the problem happens
We want the code to ensure intended behavior (if you ‘hardcode’ exceptions, for example to set distance to 0 if it doesn’t exist yet, you don’t get an error if you misspell stuf)

