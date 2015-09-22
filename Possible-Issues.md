This document aims to capture a concise and confirmed version of the known GitHub issues. 

As with all projects there are some possible issues that you may encounter while using it. Some may depend directly on this project, while others may exist due to components it relies on. Please check this document and the GitHub issues if you believe there is an issue within the project or being affected by a dependency. If you can add to the existing issue or one does not exist, please do not hesitate to create one.


# Known Issues (v0.2.0) ([List](https://github.com/marklogic/slush-marklogic-node/issues?q=is%3Aopen+is%3Aissue+label%3Abug+milestone%3A0.2.0))

* [#207] NPM/Bower Component Issues After Initial Install
  * *Cause*: Internet connectivity issues during npm install and bower install during initial slush generation
  * *Detection*: 
    * ``npm ERR!`` during initial slush generation
    * Various JavaScript module missing errors on node or browser console during app running after initial slush generation
  * *Effect*: The app or parts of it may not successfully run correctly after initial slush generation
  * *Solution*: 
     * Delete the bower_components and/or node_modules folder(s) within your project (It will not hurt anything to delete both, everything will come back assuming you have an internet connection)
     * Rerun ``npm install`` followed by ``bower install``. Watch for errors in either, warnings are generally fine. 

