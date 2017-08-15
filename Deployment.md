The compiled iOS framework is a universal binary and must be "trimmed" prior to submission to the App Store:

* Place _[trim.sh](https://github.com/gk-brown/HTTP-RPC/blob/master/Client/Objective-C/Xcode/trim.sh)_ in your project root directory
* Ensure that _trim.sh_ has execute permission (e.g. 744)
* Create a new "Run Script" build phase after the "Embed Frameworks" phase
* Rename the new build phase to "Trim Framework Executables" or similar (optional)
* Invoke the script for each framework you want to trim (e.g. `"${SRCROOT}/trim.sh" HTTPRPC`)