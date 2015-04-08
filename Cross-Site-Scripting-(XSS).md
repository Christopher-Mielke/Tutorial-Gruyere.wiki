**what is XSS**
- injecting code into a website's content you dont control

**how do you do it**
- reflected XSS: the attack is in the request itself (aka url) 
like w3.google.com/search?q=flowers+%3Cscript%3Eevil_script()%3C/script%3E
- stored XSS: attack is stored in the application (snippet) attack is triggered by browsing to a page

**how do you prevent it**
- escape or sanitize the stored data!

**how do you find it**
- alert() works as a simple test for a XSS vulnerability wether it is possible to execute Javascript on a page when it's viewed by another user