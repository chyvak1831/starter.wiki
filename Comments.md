# Navitaion

- [Default WordPress Discussion feature](#wordpress-discussion-feature)
  - [Default post settings](#default-default-post-settings)
  - [Email me whenever, Before a comment appears, Comment Moderation, Disallowed Comment Keys](#email-me-whenever-before-a-comment-appears-comment-moderation-disallowed-comment-keys)
  - [Avatars](#avatars)
- [Default WooCommerce Reviews feature](#default-woocommerce-reviews-feature)
  - [Enable reviews](#enable-reviews)
  - [Product ratings](#product-ratings)
  - [Single product page](#single-product-page)
- [Custom features](#custom-features)
  - [Privacy checkbox](#privacy-checkbox)
  - [Recaptcha](#recaptcha)
  - [Fileuploader](#fileuploader)
***
<br>




Starter uses **default WordPress comment** & **Woo reviews** features extended by custom *cool* features: recaptcha, ajax for submit comment and load to front, image field, extended rating.  

# Default WordPress Discussion feature
Default WP "discussion" setting located at `/wp-admin/options-discussion.php`.  
**Aren't all** default features supports by Starter.

### Default post settings
<img src="https://github.com/chyvak1831/starter_img/blob/master/comment/01.jpg?raw=true" alt="Comment - Default post settings">

* **"Attempt to notify any blogs linked to from the post"** and **"Allow link notifications from other blogs (pingbacks and trackbacks) on new posts"** - is recommended to keep disabled (why - read [here](https://themeisle.com/blog/wordpress-pingbacks/)).  
* **"Allow people to submit comments on new posts"** - only changing default state of Woo **"Advanced->Enable reviews"** setting when new product is been creating ([see](#single-product-page))
<br>


### Other comment settings
<img src="https://github.com/chyvak1831/starter_img/blob/master/comment/03.jpg?raw=true" alt="Comment - Other comment setting">

* **Comment author must fill out name and email** - it require name&email for submit comment. File: `woocommerce-custom\comment\comment-form.php`.
* **Users must be registered and logged in to comment (Signup has been disabled. Only members of this site can comment.)** - when enabled for unlogged users form does not available and displays related message. File: `woocommerce-custom\comment\comment-section.php`.
* **Automatically close comments on posts older than**, **Show comments cookies opt-in checkbox, allowing comment author cookies to be set**, **Enable threaded (nested) comments** - does not supports.
* **Break comments into pages with {#} top level comments per page** - in Starter sets how many comments load by default and by click "Show more". Files: `woocommerce-custom\comment\comment-section.php` and `inc\woocommerce\comment\comment.php`.
* **and the {last|first} page displayed by default** - does not supports (due no pagination for comments).
* **Comments should be displayed with the {newer|older} comments at the top of each page** - comment order: display older/newer comments on single page. Files: `woocommerce-custom\comment\comment-section.php` and `inc\woocommerce\comment\comment.php`.
<br>


### Email me whenever, Before a comment appears, Comment Moderation, Disallowed Comment Keys
<img src="https://github.com/chyvak1831/starter_img/blob/master/comment/04.jpg?raw=true" alt="Comment - Moderation">

All these settings pure backend - so works as expected.
<br><br>


### Avatars
<img src="https://github.com/chyvak1831/starter_img/blob/master/comment/05.jpg?raw=true" alt="Comment - Avatar">

Does not supports
<br><br><br><br>




# Default WooCommerce Reviews feature
Default woo "reviews" setting located at `/wp-admin/admin.php?page=wc-settings&tab=products` and on each single product in "Advanced" tab.  
**All** default woo features supports by Starter.

### Enable reviews
<img src="https://github.com/chyvak1831/starter_img/blob/master/comment/06.jpg?raw=true" alt="Woo reviews">

* **Enable product reviews** - enable/disable all reviews for all products: when disabled in loops and on single page displays nothing. Files: `woocommerce-custom\global\product-item.php` and `woocommerce\single-product.php`.
* **Show "verified owner" label on customer reviews** - display verified owners badge in review. Used in `woocommerce-custom\comment\comment-item.php`.
* **Reviews can only be left by "verified owners"** - allow reviews for verified owners only. Files: `woocommerce-custom\comment\comment-item.php` and due [woo bug](https://github.com/woocommerce/woocommerce/issues/28352) `inc\woocommerce\comment\comment-backend.php`.
<br>


### Product ratings
<img src="https://github.com/chyvak1831/starter_img/blob/master/comment/07.jpg?raw=true" alt="Woo rating">

* **Enable star rating on reviews** - enable/disable rating. Files: `inc\woocommerce\comment\comment-backend.php`, `woocommerce-custom\comment\comment-form.php`, `woocommerce-custom\comment\comment-item.php`, `woocommerce-custom\global\product-item.php`, `woocommerce\single-product.php`.
* **Star ratings should be required, not optional** - require rating when enabled. Files: `inc\woocommerce\comment\comment-backend.php`, `woocommerce-custom\comment\comment-form.php`.
<br>


### Single product page
<img src="https://github.com/chyvak1831/starter_img/blob/master/comment/02.jpg?raw=true" alt="Comment - Single Product">

Works **only when [reviews enabled for all products](#enable-reviews)** - allow to disable reviews only for some certain products. Files: `woocommerce-custom\global\product-item.php`, `woocommerce\single-product.php`.




# Custom features
Reviews extended by a few cool features, each can be enabled/disabled in customizer `/wp-admin/customize.php`.

### Privacy checkbox
Block sending comment without privacy agreeing. Files: `inc\woocommerce\comment\comment-backend.php`, `inc\woocommerce\comment\comment-customizer.php`, `woocommerce-custom\comment\comment-form.php`, `assets\js\modules\comment.js`.

### Recaptcha
Block sending comment without passing a recatpcha.
Files: `inc\recaptcha.php`, `inc\woocommerce\comment\comment-backend.php`, `inc\woocommerce\comment\comment-customizer.php`, `woocommerce-custom\comment\comment-form.php`, `assets\js\modules\comment.js`.

### Fileuploader
Files: `inc\woocommerce\comment\comment-backend.php`, `inc\woocommerce\comment\comment-customizer.php`, `woocommerce-custom\comment\comment-form.php`, `assets\js\modules\comment.js`.