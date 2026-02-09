SEC-250 Prof Patnode 

Secret words: 
Week 1: Cybersecurity
Week 2: Is 
Week 3: Not
Week 4: Trusting
Week 5:

1/22/26 Thursday 
 
KC7 cyber games
Using code and running commands, found out missing pieces of a case file on Dwake 

# **Gruyere Class Activity 2/9**

** 1 - File Upload XSS**

1. Created HTML file
<img width="358" height="170" alt="{93D07F7F-3ADC-4941-A5A2-C40439F79495}" src="https://github.com/user-attachments/assets/fe86a467-bc67-4d4f-b565-835d3e675811" />

2. Uploaded file to site 
<img width="1211" height="177" alt="{7ED09FAC-9876-45AF-806A-6CAC20D0B725}" src="https://github.com/user-attachments/assets/7d9fbaf3-7ecb-4009-8089-303291161daa" />

3. went to the site and recieved the alert 
<img width="515" height="198" alt="{ACC9B9DB-8656-4FF0-8A3F-173EF45C7405}" src="https://github.com/user-attachments/assets/e39358fa-face-494f-a104-076aae5dff76" />


**2 - Elevating Priveleges**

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
 

