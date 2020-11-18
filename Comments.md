Starter using **default WordPress comment** & **Woo reviews** features extended by custom *cool* features: recaptcha, ajax for submit comment and load to front, image field, extended rating.  

## WordPress Discussion feature.
Default WP "discussion" setting located at `/wp-admin/options-discussion.php`.  
Aren't all default features supported by Starter.

### Default post settings.
<img src="https://github.com/chyvak1831/starter_img/blob/master/comment/01.jpg?raw=true" alt="Comment - Default post settings">

* **"Attempt to notify any blogs linked to from the post"** and **"Allow link notifications from other blogs (pingbacks and trackbacks) on new posts"** is recommended to keep disabled (why - read [here](https://themeisle.com/blog/wordpress-pingbacks/)).  
* **"Allow people to submit comments on new posts"** only changing default state of Woo **"Advanced->Enable reviews"** setting when new product is been creating.
<img src="https://github.com/chyvak1831/starter_img/blob/master/comment/02.jpg?raw=true" alt="Comment - Creating New Product">
<br><br>

### Other comment settings.
<img src="https://github.com/chyvak1831/starter_img/blob/master/comment/03.jpg?raw=true" alt="Comment - Other comment setting">

* **Comment author must fill out name and email** - it require name&email for submit comment, used in file `woocommerce-custom\comment\comment-form.php` to add front validation.
* **Users must be registered and logged in to comment (Signup has been disabled. Only members of this site can comment.)** - when enabled for unlogged users form does not available and displays related message. Used in file `woocommerce-custom\comment\comment-section.php`.
* **Automatically close comments on posts older than**, **Show comments cookies opt-in checkbox, allowing comment author cookies to be set**, **Enable threaded (nested) comments** does not supports.
