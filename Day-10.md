**What we learned: **
* Ajax requests: if you trigger an Ajax request and then change something on the server, you MUST make sure that the changes doesn't conflict with the Ajax request. 
* Situation: Integration test #1 was still running with the subsequent Integration Test (#2). Integration Test #1 was passing but then it crashed the app, which meant that Integration test #2 was failing. 
* Problem: The issue was that the Ajax request for Integration test #1 was still running, but since Integration test #2 was also running **_and changing the server_**, it disrupted the Ajax Request from Integration Test #1, which caused the app to crash.
* Solution: We solved this by adding `cy.wait(3000)` to the end of Integration Test #1, which gave the Ajax request enough time to resolve before running the next test (Integration test #2). 


What we did: