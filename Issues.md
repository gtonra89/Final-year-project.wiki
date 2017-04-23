# Issues Encountered
<p>In the about section of the my app i was trying to have a html page within a html page eg have my github page load into the about.

html page of my ionic app so i decided to try and implement it via an html iframe tag in the about page i had seen on w3schools an example of how o do this so i tried out the example code on my page which worked brilliant at first with the w3schools page loading into about page on my app.

once I had this working i then tried to put my github account address link into the iframe instead of the w3schools link once I done that it kept giving me a blank iframe a bit puzzled by why i kept getting a blank screen i put a second iframe with the w3schools beside the github iframe to see if there was any difference in the code but still to no joy.
I googled numerous problems similar to mine with iframe to no use until i inspected the console log where i got an Error message saying X-Frame-Options: DENY
I then googled X-Frame-Options: DENY and github and got my answer

seeminly Github has there Xframe Options set to deny which basically will not all its github site to be displayed in an xframe panel one of the reason that github do not allow this is to do with click jacking i found this topic interesting so i done a small bit of investigating and found out the following 

<h2>Clickjacking</h2>
<p> 
Also known as a "UI redress attack", is when an attacker uses multiple transparent or opaque layers to trick a user into clicking on a button or link on another page when they were intending to click on the the top level page. Thus, the attacker is "hijacking" clicks meant for their page and routing them to another page, most likely owned by another application, domain, or both.

Using a similar technique, keystrokes can also be hijacked. With a carefully crafted combination of stylesheets, iframes, and text boxes, a user can be led to believe they are typing in the password to their email or bank account, but are instead typing into an invisible frame controlled by the attacker.
</p>
<h2>Defending against Clickjacking</h2>
<p>
There are two main ways to prevent clickjacking:<br>
1.Sending the proper X-Frame-Options HTTP response headers that instruct the browser to not allow framing from other domains<br>
2.Employing defensive code in the UI to ensure that the current frame is the most top level window
</p>

<h2>X-Frame-Options</h2>
<p>Introduced in 2009 in Internet Explorer 8 was a new HTTP header X-Frame-Options which offered a partial protection against clickjacking and was shortly after adopted by other browsers (Safari,Firefox,Chrome,and Opera). The header, when set by website owner, declares its preferred framing policy: values of DENY, SAMEORIGIN, or ALLOW-FROM origin will prevent any framing, framing by external sites, or allow framing only by the specified site, respectively. In addition to that, some advertising sites return a non-standard ALLOWALL value with the intention to allow framing their content on any page (equivalent of not setting X-Frame-Options at all).
In 2013 the X-Frame-Options header has been officially published as RFC 7034, but is not an internet standard. The document is provided for informational purposes only.
Content Security Policy

The frame-ancestors directive of Content Security Policy (introduced in version 1.1) can allow or disallow embedding of content by potentially hostile pages using iframe, object, etc. This directive obsoletes the X-Frame-Options directive. If a page is served with both headers, the frame-ancestors policy should be preferred by the browser.although some popular browsers disobey this requirement.
</p>
<h2> Conclusion of Problem </h2>
after this issue i then acid stripped a old setup of an about page i used last semester for Data Representation which had a nice style layout and github logo link that when clicked on will direct you to my github page where my wiki is located
<br>
<h2>Document Navigation</h2>
<pre><a href="https://github.com/gtonra89/Final-year-project/wiki/Home">Home</a>&#9;</pre>
<pre><a href="https://github.com/gtonra89/Final-year-project/wiki/Introduction">Introduction</a>&#9;</pre>
<pre><a href="https://github.com/gtonra89/Final-year-project/wiki/Architecture">Architecture</a>&#9;</pre>
<pre><a href="https://github.com/gtonra89/Final-year-project/wiki/Technology-Used">Technology Used</a>&#9;</pre>
<pre><a href="https://github.com/gtonra89/Final-year-project/wiki/System-Requirements">System Requirements</a>&#9;</pre>
<pre><a href="https://github.com/gtonra89/Final-year-project/wiki/Run-The-Application">Run-The-Application</a>&#9;</pre>
<pre><a href="https://github.com/gtonra89/Final-year-project/wiki/Features">Features</a>&#9;</pre>
<pre><a href="https://github.com/gtonra89/Final-year-project/wiki/Future-Development">Future Development</a>&#9;</pre>
<pre><a href="https://github.com/gtonra89/Final-year-project/wiki/MLAB-Database-Structure">Database-Structure</a>&#9;</pre>
<pre><a href="https://github.com/gtonra89/Final-year-project/wiki/Conclusion">Conclusion</a>&#9;</pre>