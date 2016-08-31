<div id="top" name="top"></div>
Please bear with us, the documentation is at this time quite incomplete, and is here mainly to give prospective user's and idea of what LibreCMS contains.

The Administration Area uses a Modified Bootstrap for styling.

We've developed LibreCMS to be able to use any CSS/HTML/Javascript Framework for the front end, and have purposely kept the styling from the Front End and Administration seperate so they don't conflict.

 * [Login Page](#login-page)
 * [Statistics Page](#statistics-page)
 * [Pages Page](#pages-page)
  * [Edit](#pages-edit)
 * [Content Page](#content-page)
  * [Cards View](#content-cards-view)
  * [List View](#content-list-view)
  * [Edit Content Page](#content-edit)
 * [Bookings Page](#bookings-page)
  * [Calender View](#bookings-calendar-view)
  * [List View](#bookings-list-view)
  * [Edit Booking](#booking-edit)
 * [Orders](#orders)
  * [Edit Order](#order-edit)
 * [Media](#media)
 * [Messages](#messages)
 * [Accounts](#accounts)
  * [Cards View](#account-cards-view)
  * [List View](#account-list-view)
  * [Edit Account](#account-edit)
 * [Preferences](#preferences)
  * [Theme](#preferences-theme)
  * [Contact](#preferences-contact)
  * [Interface](#preferences-interface)
  * [Banking](#preferences-banking)
  * [SEO](#preferences-seo)
  * [Security](#preferences-security)
 * [Activity](#activity)

###Login Page:
[[images/admin.login.png]]
[Top](#top)

###Dashboard Page:
The Dashboard Page displays some information collected by LibreCMS, and if a Google Client ID is entered in the Dashboard Settings Page, and Enabled, will display some Google Analytics Statistics, as shown below.

#### Dashboard Main Page:
[[images/admin.dashboard.png]]

#### Dashboard Settings Page:
[[images/admin.dashboard.settings.png]]
[Top](#top)

###Pages Page:
[[images/admin.pages.png]]

####Pages Edit:
[[images/admin.pages.edit.png]]
[Top](#top)

###Content Page:
The Content Page has two View types that can be chosen, "Cards", and "List":

####Content Cards View:
[[images/admin.content.cards.png]]

####Content List View:
[[images/admin.content.list.png]]

Content can be added using the "Add" button, and choosing the Content Type you wish to add. You will be taken to the Editing page for the newly created content:

[[images/admin.content.add.png]]

You can use "Show" to display only one type of Content (in case your confused when using LibreCMS that not all Content Type's are shown, it's because only Content Type's that have been created via "Add" are shown):

[[images/admin.content.show.png]]

####Content Edit:
The image below, indicates what is editable in the Content Page. Some sections displayed depend on the Content Type, and done so mainly to remove confusion between Content Type's:

[[images/admin.content.edit.png]]
[Top](#top)

###Bookings Page:
The Bookings Page as two View types that can be chosen, "Calendar", and "List":

####Bookings Calendar View:
The Calendar display, uses the [FullCalendar](https://github.com/fullcalendar/fullcalendar) addon:

[[images/admin.bookings.calendar.png]]

####Bookings List View:
[[images/admin.bookings.list.png]]

####Booking Edit:
[[images/admin.bookings.edit.png]]
[Top](#top)

###Orders:
[[images/admin.orders.png]]

####Order Edit:
[[images/admin.orders.edit.png]]
[Top](#top)

###Media:
[[images/admin.media.png]]
[Top](#top)

###Messages:
The Messages area is currently still being worked on.

[[images/admin.messages.png]]
[Top](#top)

###Accounts:
The Content Page has two View types that can be chosen, "Cards", and "List":

####Account Cards View:
[[images/admin.accounts.cards.png]]

####Account List View:
[[images/admin.accounts.list.png]]

####Account Edit:
[[images/admin.accounts.edit.png]]
[Top](#top)

###Preferences:
####Preferences Theme:
[[images/admin.preferences.theme.png]]

####Preferences Contact:
[[images/admin.preferences.contact.png]]

####Preferences Interface:
[[images/admin.preferences.interface.png]]

####Preferences Banking:
[[images/admin.preferences.banking.png]]

####Preferences SEO:
[[images/admin.preferences.seo.png]]

####Preferences Security:
The Security area is currently still be worked on.

[[images/admin.preferences.security.png]]
[Top](#top)

###Activity:
The Activity Page is, essentially a simple Logs page that is stored in the Database, shows who edited Content Items, and in some cases allows Content Changes to be Reversed.

[[images/admin.activity.png]]
[Top](#top)
