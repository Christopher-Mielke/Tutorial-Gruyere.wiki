**what is XSS**
- injecting code into a website's content you don't control in order to gain access to user information from other users circumventing the browser's same origin policy

**how do you do it**
- reflected XSS: the attack is in the request itself (aka url) 
like w3.google.com/search?q=flowers+%3Cscript%3Eevil_script()%3C/script%3E
- stored XSS: attack is stored in the application (snippet) attack is triggered by browsing to a page
- upload a .html file with a script inside

**how do you prevent it**
- escape or sanitize the stored data!
- host content on a separate domain, to prevent the script from gaining access to content from your domain

**how do you find it**
- alert() works as a simple test for a XSS vulnerability whether it is possible to execute JavaScript on a page when it's viewed by another user