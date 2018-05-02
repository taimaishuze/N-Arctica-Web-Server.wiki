## Rony Valle Lopez

**My role:**
* Help out the rest of the team with any support they needed
* Work together with Jorge to create the content for the N-Arctica web page. 
* Create extra content the team needed.

***
### Utilizing the web server
A web server that doesn't host a website is pointless, so we brainstormed ideas as to how we wanted to 
utilize the web server and involve the rest of the class. We eventually came to the conclusion that
having a website that had a web page for each of the teams and a home page that showcased the whole class was the best way to utilize this web server. So in the beginning we were debating as to how we wanted our page to look like. Two different designs were put together one by Don and the other by Jorge. In a moment, Don and Jorge will each talk about their individual designs. Our main goal with the website was to not just showcase our team but to include all the other teams as well. We wanted the website to be a tool that the rest of the teams could use to showcase their project. 

#### What is HTML and why was it important? 
HTML stands for Hyper Text Markup Language. HTML is the set of markup symbols or codes placed in a file intended
for the display on a web browser. The web browser renders the code in the HTML file and displays the web page documents and associated files.
**It was important to our team because its was the language used to create our website!** 
HTML consists of a series of tags typed into a text editor (nano or vi).
How the bare bones of an HTML file looks like:


> - `<!DOCTYPE html>` _The first line of code in your file. Identifies the version of HTML contain in you document._ 
> - `<html lang="en">` _Its purpose is to indicate that that the document is HTML formatted_ 
> - `<head>` _> Contains information that describes the web page document._
> - `<title>MyWebpage</title>` _#Configures the text that will appear in the tittle bar of the browser window._
> - `<meta charset="utf-8">` _#Character encoding set, in this case utf-8 is used, which is a form of Unicode._
> - `</head>` _#closes the head section_
> - `<body>` _#Contains the text and elements that will display directly on the web page in the browser window._
> - **Hello World!!**
> - **Everything inside the body tags is displayed to the Browser window.**
> - `</body>` _#Closes the body of the webpage._
> - `</html>` #_Closes the html file._
 
***

### How to edit the HTML Files

We wanted each team to edit their own web page. So I created the following instructions.

***

STEPS TO EDIT WEBPAGE VIA TERMINAL:

> 1. Get access to the `sootsplash.csci2461.com` domain using ssh. The command is:
`ssh name@sootsplash.csci2461.com`
> 2. Once in your account use this command to change directory to where the html files are located: `cd /var/www/html`
> 3. Do an `ls -l` to see the files in that directory.
> 4. Find your `team_name.html` file
> 6. nano or vi your team_name.html to view the source code. `nano team_name.html`
> 7. Make your changes under where it reads "Keep content below this lines" Your team name should be there. 
> 8. Save your changes. `Ctrl x Enter`
> 9. Open [https://sootsplash.csci2461.com](https://sootsplash.csci2461.com) in your browser. Navigate to your teams page within the website..the changes should now be visible. 

***

STEPS TO EDIT THE WEBPAGE VIA GITHUB:

> 1. Log in to your Github account [https://github.com/](https://github.com/)
> 2. Navigate to the correct repository [https://github.com/taimaishuze/sootsplash.html](https://github.com/taimaishuze/sootsplash.html)
> 3. Once In repository mentioned above click on the green button that reads "clone or download"
> 4. Copy the URL that is on the box that pops out `https://github.com/taimaishuze/sootsplash.html.git`.
> 5. Open your terminal and navigate to a desire directory.
> 6. Now do a `git clone https://github.com/taimaishuze/sootsplash.html.git`
> 7. You now have the Github repository in your local machine.
> 8. Go bananas making your changes.
> 9. Do a `git push` to push your edits to the website
> 10. Your changes will be reviewed and merge to the master branch.

HTML helpful links:

* [https://www.w3schools.com/html/](https://www.w3schools.com/html/)
* [https://www.codecademy.com/learn/learn-html](https://www.codecademy.com/learn/learn-html)
* [https://html.com/wp-content/uploads/html-cheat-sheet.pdf](https://html.com/wp-content/uploads/html-cheat-sheet.pdf) 

| Problems | Solved |
|----------------|--------------|