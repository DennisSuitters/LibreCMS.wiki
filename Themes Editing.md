Editing Themes is as easy as writing HTML5, and adding in your chosen CSS Frameworks classes for styling, or your own custom CSS classes and Styles.

We urge you to follow the guideline for laying out your HTML using the ARIA Schema, which will help give your site the best SEO enabled layout. You can follow a guideline from [ARIA Bones](http://ariabones.com/).

Firstly, let's explore the folder and file structure.

Themes are stored in the layout/ in their own folder labelled as the name of the theme without spaces or special characters.
The "theme.ini" file contains the theme information like the "Name" of the theme, the "Creator". The Default theme .ini file is set out as below:

````
title = "Default-Bootstrap"
version = "v140706"
creator = "Studio Junkyard"
creator_url = "http://www.studiojunkyard.com/"
preview = "theme.jpg"
description = "Default Theme for LibreCMS, somewhere to start."
[settings]
icon_container = "i"
notification_error = "alert alert-danger animated fadeInDown"
notification_success = "alert alert-success animated fadeInDown"
notification_info = "alert alert-info animated fadeInDown"
notification_remove = "animated fadeOutDown"
settings_errorInput = " has-error"
settings_hidden = " hidden"
settings_show = ""
settings_successInput = " has-success"
contactus_success = '<div class="alert alert-success">Thank You for Contacting Us.</div>'
contactus_error = '<div class="alert alert-danger">There was an Issue Sending Your Message.</div>'
booking_success = '<div class="alert alert-success">Thank You for Making a Booking.</div>'
booking_error = '<div class="alert alert-danger">There was a problem adding the Booking.</div>'
booking_info = '<div class="alert alert-info">The Date and or Time Chosen is already Booked Out. Please select another Date or Time.</div>'
comment_success = '<div class="alert alert-success">Comment Added, waiting for Approval.</div>'
comment_error = '<div class="alert alert-danger">There was an Issue adding your Comment.</div>'
cart_empty = '<div class="alert alert-info">There are no items in the Cart.</div>'
cart_success = '<div class="alert alert-success">Thank you for placing an Order, a representative will process your order as soon as humanly possible</div>'
cart_error = '<div class="alert alert-danger">There was an Issue placing your Order.</div>'
cart_suspend = '<div class="alert alert-danger">The account associated with the details provided has been suspended, or the email supplied is invalid.</div>'
````

As you can see the "theme.ini" contains the themes Title, Version, Creator, Creator URL, and Description. This information shows up in the Administration Theme Chooser panel, which makes changing themes as easy as point and click.

The "theme.jpg" image is displayed in the Theme Chooser so a preview can be shown for easy selection. Images can be .jpg, or .png and be 555px X 540px. The images are displayed in a responsive manner depending on the width of the browser.

The `[settings]` section of theme.ini controls different aspects depending on the CSS Framework used to display content on the Main, or Front End area's, and enables Theme editors to change notifications, and special formatting depending on how the chosen Framework needs to format displayed markup.

`notification_error/success/info` dictate what CSS Class names the system will swap to depending on user actions, and notifications the system needs to give. Normally, the Error message will have a `<div id="notification_error" class="hidden">There was an issue</div>` The system will target the id "notification_error", and swap out the hidden class name for "alert alert-danger animated fadeInDown". These classes belong to Bootstrap, and LibreICONS for the Animation.

`notification_remove` holds the class names to use if an area needs to be removed, say for e.g. a sucessful result occurs when making a booking, or sending a contact message.

`settings_errorInput` holds the error class to append for forms fields when a user inputs data that results in an error.

`settings_hidden` holds the class to hide content.

`settings_show` holds the class to show content.

`settins_successInput` hold the class for successful outcomes.

`contactus_success` holds the html markup, including classes when a user successfully send a contact message.

`contactus_error` holds the html markup, including classes when there is an error when sending a contact message.

`booking_success` holds the html markup, including classes when a booking is successfully created.

`booking_error` holds the html markup, including classes when a booking is unsuccessful.

`booking_info` holds the html markup, including classes when there isn't an actual error, but other information needs to be displayed.

`comment_success`

`comment_error`

`cart_empty`

`cart_success`

`cart_error`

`cart_suspend`
