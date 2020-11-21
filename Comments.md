Starter using **default WordPress comment** & **Woo reviews** features extended by custom *cool* features: recaptcha, ajax for submit comment and load to front, image field, extended rating.  

# WordPress Discussion feature.
Default WP "discussion" setting located at `/wp-admin/options-discussion.php`.  
Aren't all default features supported by Starter.


### Default post settings.
<img src="https://github.com/chyvak1831/starter_img/blob/master/comment/01.jpg?raw=true" alt="Comment - Default post settings">

* **"Attempt to notify any blogs linked to from the post"** and **"Allow link notifications from other blogs (pingbacks and trackbacks) on new posts"** - is recommended to keep disabled (why - read [here](https://themeisle.com/blog/wordpress-pingbacks/)).  
* **"Allow people to submit comments on new posts"** - only changing default state of Woo **"Advanced->Enable reviews"** setting when new product is been creating (see screenshot below):
<img id="single_product_review_setting" src="https://github.com/chyvak1831/starter_img/blob/master/comment/02.jpg?raw=true" alt="Comment - Creating New Product">
<br><br>


### Other comment settings.
<img src="https://github.com/chyvak1831/starter_img/blob/master/comment/03.jpg?raw=true" alt="Comment - Other comment setting">

* **Comment author must fill out name and email** - it require name&email for submit comment. Used in file `woocommerce-custom\comment\comment-form.php`.
* **Users must be registered and logged in to comment (Signup has been disabled. Only members of this site can comment.)** - when enabled for unlogged users form does not available and displays related message. Used in file `woocommerce-custom\comment\comment-section.php`.
* **Automatically close comments on posts older than**, **Show comments cookies opt-in checkbox, allowing comment author cookies to be set**, **Enable threaded (nested) comments** - does not supports.
* **Break comments into pages with {#} top level comments per page** - in Starter sets how many comments load by default and by click "Show more". Used in files `woocommerce-custom\comment\comment-section.php` and `inc\woocommerce\comment\comment.php`.
* **and the last page displayed by default** - does not supports.
* **Comments should be displayed with the {newer|older} comments at the top of each page** - comment order: display older/newer comments on single page. Used in files `woocommerce-custom\comment\comment-section.php` and `inc\woocommerce\comment\comment.php`.
<br><br>


### Email me whenever, Before a comment appears, Comment Moderation, Disallowed Comment Keys
<img src="https://github.com/chyvak1831/starter_img/blob/master/comment/04.jpg?raw=true" alt="Comment - Moderation">

All these settings pure backend - so works as expected.
<br><br>


### Avatars
<img src="https://github.com/chyvak1831/starter_img/blob/master/comment/05.jpg?raw=true" alt="Comment - Avatar">

Does not supports
<br><br>


# WooCommerce Reviews feature.
Default woo "reviews" setting located at `/wp-admin/admin.php?page=wc-settings&tab=products` and on each single product in "Advanced" tab.  
All default woo features supported by Starter.

### Enable reviews
<img src="https://github.com/chyvak1831/starter_img/blob/master/comment/06.jpg?raw=true" alt="Woo reviews">

* **Enable product reviews** - enable/disable all reviews for all products: when disabled in loops and single displays nothing. Used in files `woocommerce-custom\global\product-item.php` and `woocommerce\single-product.php`. **Please notice**: this setting could be overwritten on [single product page](#single_product_review_setting)
* **Show "verified owner" label on customer reviews** - display verified owners badge in review. Used in `woocommerce-custom\comment\comment-item.php`.
* **Reviews can only be left by "verified owners"** - allow reviews for verified owners only. Used in files `woocommerce-custom\comment\comment-item.php` and due woo bug `inc\woocommerce\comment\comment-backend.php`.

<br><br>

### Product ratings
<img src="https://github.com/chyvak1831/starter_img/blob/master/comment/07.jpg?raw=true" alt="Woo rating">