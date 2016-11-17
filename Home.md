Welcome to the fifoScrollDown wiki which is destinated to developers!

This demo app uses the following swift files: 
* AppDelegate.swift
* ViewController.swift
* loremipsum.swift
* MaxSizeImageBuffer

The ViewController class handles the user interface with two @IBoutlets for a TextView and a Label. Two @IBActions buttons start the test (func test) and confirm the submission of an input text (func enter). 

The Swift 3 file loremIpsum.swift (class Requester) loads 100 chapters of dummy text from the website [loripsum.net](http://loripsum.net/api/100/short/plaintext). The related content is currently not used in this demo.

The main class is MaxSizeMessageBuffer. This class uses three methods
* initialize()
* readAllMessages()
* addNewMessage()

and a structure
* RingBuffer