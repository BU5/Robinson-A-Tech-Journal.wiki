SEC-250 Prof Patnode 

Secret words: 
Week 1: Cybersecurity
Week 2: Is 
Week 3: Not
Week 4: Trusting
Week 5: Printers,
Week 6: Cameras,
Week 7: Brand
Week 8: New
Week 9: Users
Week 10: Or
Week 11: Accounts,
Week 12:
Week 13:
Week 14:

1/22/26 Thursday 
 
KC7 cyber games
Using code and running commands, found out missing pieces of a case file on Dwake 

# **Gruyere Class Activity 2/9**

**1 - File Upload XSS**

1. Created HTML file
<img width="358" height="170" alt="{93D07F7F-3ADC-4941-A5A2-C40439F79495}" src="https://github.com/user-attachments/assets/fe86a467-bc67-4d4f-b565-835d3e675811" />

2. Uploaded file to site 
<img width="1211" height="177" alt="{7ED09FAC-9876-45AF-806A-6CAC20D0B725}" src="https://github.com/user-attachments/assets/7d9fbaf3-7ecb-4009-8089-303291161daa" />

3. went to the site and recieved the alert 
<img width="515" height="198" alt="{ACC9B9DB-8656-4FF0-8A3F-173EF45C7405}" src="https://github.com/user-attachments/assets/e39358fa-face-494f-a104-076aae5dff76" />


**2 - Elevating Privileges**

1. Navigated to https://google-gruyere.appspot.com/391344454784117426648855720487095419643/saveprofile?action=update&is_admin=True&uid=username where "username" is my username 

2. Logged out and Logged back into the site to gain a new cookie 
<img width="478" height="87" alt="{CC978C48-E372-409A-916A-0452E6DC8FD8}" src="https://github.com/user-attachments/assets/0f6411ab-1235-4d9f-8817-8badea199742" />

3. I now have admin permissions and can manage the server. 
<img width="620" height="68" alt="{62D4C0BD-361C-4D15-9AFC-A43E09CB4BEE}" src="https://github.com/user-attachments/assets/fa9f908f-bf3c-45e0-a911-6ffcbd663d1c" />

<img width="1380" height="343" alt="{C5C8D80E-F845-49AA-A43C-9AE3F00DD01D}" src="https://github.com/user-attachments/assets/64d19aa3-729d-4ab1-9a39-f958701d8e4e" />

**3 - Cookie Manipulation**

1. After discovering what the format of gruyeres cookies looks like, I can use that formatting to create myself an account with admin permissions (https://google-gruyere.appspot.com/391344454784117426648855720487095419643/saveprofile?action=new&uid=administrator|admin|author&pw=secret) 

<img width="1273" height="228" alt="{2B6FB3E2-746D-4757-AC8A-EAB09AE7B2E7}" src="https://github.com/user-attachments/assets/766cc284-7c38-418c-b321-2144fe103e0c" />

2. I now have elevated permissions by manipulating my cookie to get admin

<img width="1117" height="371" alt="{4CC4CFDC-841E-4052-B463-B1F3C365D0B4}" src="https://github.com/user-attachments/assets/773d0d66-f937-45bc-9576-2543d24daeed" />

**4 - DoS overloading the server**

1. created a file "menubar.gtl" 
<img width="824" height="379" alt="{43099316-7D75-4F9A-8978-72A333A317F7}" src="https://github.com/user-attachments/assets/c2798608-86d5-4e72-bdf3-ae25d6e3556f" />

2. created a new user named ../resources to load the file to the resources directory

<img width="1238" height="416" alt="{F7B9F8D6-B01C-4A4D-9264-CF1510C0AE34}" src="https://github.com/user-attachments/assets/741af274-471d-40a5-8fd9-9ecb157257bc" />

3. upon clicking the "upload" button, it overloads the server and the server crashes. Successful DoS!

<img width="535" height="283" alt="{61DF5437-C3AF-467C-B64F-3FF87103092C}" src="https://github.com/user-attachments/assets/a82dd417-e6d1-4b5b-8331-4fe69604a158" />
 
**5 - XXSI**

1. Created an html file including code to run script from another domain
<img width="602" height="213" alt="{7A0A2D24-5C88-4168-AC35-5864E237E010}" src="https://github.com/user-attachments/assets/aa7bd398-1c34-4846-9dee-8f0a73872ca4" />

2. Opened the html file from file explorer, and after it executed, I got the popup with no secret snippet.

<img width="471" height="165" alt="{4581D3BA-BEF5-4815-BA6D-F46DA46FF571}" src="https://github.com/user-attachments/assets/395bcc52-d3ee-4493-9a8e-35f8740a8bd0" />


3. I troubleshooted, and altered the code url slightly, and then it worked. 

<img width="1210" height="60" alt="{DD11E361-6EA0-4179-A995-ED102B37A59C}" src="https://github.com/user-attachments/assets/e3ef586b-f99d-42b8-a9db-47bed7fff8a7" />

**6 - DoS quit the server**

1. Because of a bug, I can make a request to https://google-gruyere.appspot.com/501389938432629874294260482699884792328/quitserver and the server quits. Normally, you should need to be logged in with admin permissions, but /quitserver isnt in protected URLS, allowing anyone to execute it.

<img width="756" height="116" alt="{1CC38B4C-91D9-44DC-849A-000047059652}" src="https://github.com/user-attachments/assets/59e9a331-ff58-4972-8909-0daaf9a640b4" />


**7 -  Reflected XSS**

1. Created a url (https://google-gruyere.appspot.com/501389938432629874294260482699884792328/<script>alert(1)</script>) that restarts the server, forces the user to refresh, and then prompts them with an alert.

2. I convinced "bob" to click the link, and he saw this alert: 

<img width="465" height="155" alt="{4C446F20-E618-4DF3-BD21-9196FC37FD3B}" src="https://github.com/user-attachments/assets/034cc439-a9b9-4371-8ef4-4a349aa6be90" />


**8 - Phishing via AJAX**

1. Created an account with the username "menu-right", and then added a snippet with script that adds fake sign in and sign up buttons identical to the normal ones that take you to evil.example.com, a super scary malicious website.

<img width="1253" height="581" alt="{08A46A45-ABD7-43AD-A4FB-F7793B0813B5}" src="https://github.com/user-attachments/assets/1826d36a-7f04-4e98-b142-626318ec74f1" />

2. I am a silly guy, and accidentally clicked the sign in button, and got taken to evil.example.com. Oh No! 

<img width="1236" height="764" alt="{E7326D53-923B-47FB-8542-12D53D7236B5}" src="https://github.com/user-attachments/assets/c70e9291-c997-45d9-a7d0-7c9f57598ceb" />

**9 - Info Disclosure #1** 

1. navigated to the debug dump page; https://google-gruyere.appspot.com/501389938432629874294260482699884792328/dump.gtl 

<img width="1295" height="874" alt="image" src="https://github.com/user-attachments/assets/07d5bd24-251e-4ac4-84cf-0cc28cb3d8c6" />

I was able to view the username and password privilege level, secret snippets, and page url for every user I had ever created on gruyere. 

**10 - Stored XXS**

1. created a snippet with code 

<img width="662" height="291" alt="image" src="https://github.com/user-attachments/assets/e9ecbdb0-6bc5-4cff-b69a-6cf5e791ec9e" />

2. I now have a "read this!" button next to my snippet

<img width="1215" height="346" alt="image" src="https://github.com/user-attachments/assets/4648de09-45b1-43df-a30f-3bb7b20f04e0" />

3. If I hover over/click it, I get prompted with an alert. 

<img width="930" height="389" alt="image" src="https://github.com/user-attachments/assets/c35eb7a9-5e7b-4118-bd5e-77b6dbf20aeb" />

--------- Reflection Questions ----------
Challenge 1 Reflection Question Responses:
Look at the [OWASP Top 10](https://owasp.org/Top10/2025/) site; what categories would the vulnerabilities you found fit into, if any?
Response: The categories of vulnerabilities I found I think fit into [A02:2025 - Security Misconfiguration] , and [A06:2025 - Insecure Design] due to the fact we were able to manipulate the site in the manner we did. 

What kind of impact could this vulnerability have?
Response: On a normal site that isn't the google gruyere site, misconfigured security settings and an insecure design interface could lead to a devastating cyber attack, which would have a substantial financial and systematic impact. 

How would you fix this vulnerability?
Response: I would hire someone to pen test my site and figure out what in my security settings and design is insecure and insufficient. Upon figuring out what my vulnerabilities are, I would take the necessary proper measures to ensure everything is secure and properly configured for maximum security.  