Congrats! You have successfully installed micronPHP. Now start building a simple login page using micronPHP.


A view is an actual page that you would see through a browser. For example, if a user requests the page http://yourwebsite.com/login , micronPHP looks for a controller and view named `login.php`. If it is found, the controller and / or view named `login.php` will be executed.

> However you can change this default behavior using Routes. We will learn about that later.


**First, let's create a view.**

So, we are going to create a login page. For this goto views folder and create a new file named `login.php`.
Write the HTML code for a login form here with three items, a username field , password field and a login button.
And make sure that the form method is POST.

For the form action, you need to use the controller name. In this case `login`. But I won't suggest using the controller name directly, as it may cause conflict while dealing with inner level pages.

You can use the `route()` function for this purpose. So here, the code will be - 
`<form method="post" action="<?php echo route('login')?>">`

Done. You created your login view. Just browse to localhost/projectFolder/login to see the login form that you've created. 

Now proceed to creating a controller to capture the form when the user clicks Login button