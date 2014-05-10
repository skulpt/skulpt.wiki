# Testing the turtle lib

If you want to add a test for the turtle library you should follow the following route:

1. goto `/test/turtle/` open `createReferenceImage.html`
2. enter the turtle code you want to test 
3. give the test a name 
4. choose whether or not you want a animated or a non-animated test
5. run the code
4. save the testcode (see below the canvas for the outputted code)
5. copy and past the code in the correct describe in `TurtleSpec.js` in the folder `spec`

Check whether or not the tests work:

1. open `SpecRunner.html` in your browser. 
2. see if the test you added works.
3. if the diff is completely black but the test fails you should probably add a tolerance to the image diff function. 
