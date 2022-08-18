# Navitaion

- [Default WordPress Discussion feature](#default-wordpress-discussion-feature)
  - [Default post settings](#default-post-settings)
  - [Email me whenever, Before a comment appears, Comment Moderation, Disallowed Comment Keys](#email-me-whenever-before-a-comment-appears-comment-moderation-disallowed-comment-keys)
  - [Avatars](#avatars)
- [Default WooCommerce Reviews feature](#default-woocommerce-reviews-feature)
  - [Enable reviews](#enable-reviews)
  - [Product ratings](#product-ratings)
  - [Single product page](#single-product-page)
- [Custom WordPress Discussion feature](#custom-wordpress-discussion-feature)
  - ["Privacy Policy" checkbox](#privacy-policy-checkbox)
  - [Fileuploader](#fileuploader)
  - [Ajax load comments](#ajax-load-comments)
  - [Ajax load comment image modal](#ajax-load-comment-image-modal)
  - [Ajax send comment](#ajax-send-comment)
  - [Validation](#validation)
- [Custom WooCommerce Reviews feature](#custom-woocommerce-reviews-feature)
  - [Extended rating](#extended-rating)
  - [Low-rating popup](#low-rating-popup)
- [Code](#code)
***
<br>




Starter uses **default WordPress comment** & **default Woo reviews** features extended by custom *cool* features: privacy checkbox, recaptcha, fileuploader, ajax for submit comment and load to front, extended rating (woo only), low-rating popup (woo only).

There are two **different template sets for WordPress and WooCommerce**.

# Default WordPress Discussion feature
Default WP "discussion" setting located at `/wp-admin/options-discussion.php`  
**Aren't all** default features supports by Starter.

### Default post settings
<img src="https://raw.githubusercontent.com/chyvak1831/starter_img/master/screenshots/comment/01.jpg" alt="Comment - Default post settings">

* **"Attempt to notify any blogs linked to from the post"** and **"Allow link notifications from other blogs (pingbacks and trackbacks) on new posts"** - is recommended to keep disabled (why - read [here](https://themeisle.com/blog/wordpress-pingbacks/)).  

* **"Allow people to submit comments on new posts"** - only changing default state of Woo **"Advanced->Enable reviews"** setting when new product is been creating ([see](#single-product-page))
<br>


### Other comment settings
<img src="https://raw.githubusercontent.com/chyvak1831/starter_img/master/screenshots/comment/03.jpg" alt="Comment - Other comment setting">

* **Comment author must fill out name and email** - it require name&email for submit comment.
<br>Files:
    * `templates\comment\comment-form.php` - template for WP
    * `woocommerce-custom\comment\comment-form.php` - template for Woo

* **Users must be registered and logged in to comment (Signup has been disabled. Only members of this site can comment.)** - when enabled for unlogged users form does not available and displays related message.
<br>Files:
    * `templates\comment\comment-section.php` - template for WP
    * `woocommerce-custom\comment\comment-section.php` - template for Woo

* **Automatically close comments on posts older than**, **Show comments cookies opt-in checkbox, allowing comment author cookies to be set**, **Enable threaded (nested) comments** - does not supports.

* **Break comments into pages with {#} top level comments per page** - in Starter sets how many comments load by default and by click "Show more".
<br>Files:
    * `inc\comment\comment.php`
    * `templates\comment\comment-section.php` - template for WP
    * `woocommerce-custom\comment\comment-section.php` - template for Woo

* **and the {last|first} page displayed by default** - does not supports (due no pagination for comments).

* **Comments should be displayed with the {newer|older} comments at the top of each page** - comment order: display older/newer comments on single page.
<br>Files:
    * `inc\comment\comment.php`
    * `templates\comment\comment-section.php` - template for WP
    * `woocommerce-custom\comment\comment-section.php` - template for Woo
<br>


### Email me whenever, Before a comment appears, Comment Moderation, Disallowed Comment Keys
<img src="https://raw.githubusercontent.com/chyvak1831/starter_img/master/screenshots/comment/04.jpg" alt="Comment - Moderation">

All these settings pure backend - so works as expected.
<br><br>


### Avatars
<img src="https://raw.githubusercontent.com/chyvak1831/starter_img/master/screenshots/comment/05.jpg" alt="Comment - Avatar">

Does not supports
<br><br><br><br><br>




# Default WooCommerce Reviews feature
Default woo "reviews" setting located at `/wp-admin/admin.php?page=wc-settings&tab=products` and on each single product in "Advanced" tab.  
**All** default woo features supports by Starter.

### Enable reviews
<img src="https://raw.githubusercontent.com/chyvak1831/starter_img/master/screenshots/comment/06.jpg" alt="Woo reviews">

* **Enable product reviews** - enable/disable all reviews for all products: when disabled in loops and on single page displays nothing.
<br>Files:
    * `woocommerce\single-product.php`
    * `woocommerce-custom\global\product-item.php`

* **Show "verified owner" label on customer reviews** - display verified owners badge in review.
<br>Files:
    * `woocommerce-custom\comment\comment-item.php`

* **Reviews can only be left by "verified owners"** - allow reviews for verified owners only.
<br>Files:
    * `woocommerce-custom\comment\comment-item.php`
<br>


### Product ratings
<img src="https://raw.githubusercontent.com/chyvak1831/starter_img/master/screenshots/comment/07.jpg" alt="Woo rating">

* **Enable star rating on reviews** - enable/disable rating.
<br>Files:
    * `inc\comment\comment-backend.php`
    * `woocommerce\single-product.php`
    * `woocommerce-custom\comment\comment-form.php`
    * `woocommerce-custom\comment\comment-item.php`
    * `woocommerce-custom\global\product-item.php`

* **Star ratings should be required, not optional** - require rating when enabled.
<br>Files:
    * `inc\comment\comment-backend.php`
    * `woocommerce-custom\comment\comment-form.php`
<br>


### Single product page
<img src="https://raw.githubusercontent.com/chyvak1831/starter_img/master/screenshots/comment/02.jpg" alt="Comment - Single Product">

Works **only when [reviews enabled for all products](#enable-reviews)** - allow to disable reviews only for some certain products.  
Files:
 * `woocommerce\single-product.php`
 * `woocommerce-custom\global\product-item.php`
<br><br><br><br><br>




# Custom WordPress Discussion feature
WordPress Discussion feature extended by a few _cool_ features, each can be enabled/disabled in customizer `/wp-admin/customize.php` -> Starter Theme -> Comments.


### "Privacy Policy" checkbox
<img src="https://raw.githubusercontent.com/chyvak1831/starter_img/master/screenshots/comment/since2.0.0/10.jpg" alt="Comment - 'Privacy Policy' checkbox">

Block sending comment without privacy agreeing.  
Files:
 * `assets\js\modules\wp\comment\comment.js`
 * `inc\comment\comment-backend.php`
 * `inc\comment\comment-customizer.php`
 * `templates\comment\comment-form.php` - template for WP
 * `woocommerce-custom\comment\comment-form.php` - template for Woo
<br><br>


### Fileuploader
<img src="https://raw.githubusercontent.com/chyvak1831/starter_img/master/screenshots/comment/since2.0.0/12.jpg" alt="Comment - File">

Files:
 * ACF `Comment additional fields`
 * `assets\js\modules\wp\comment\comment.js`
 * `assets\js\modules\wp\comment\fileuploader.js`
 * `assets\scss\theme\snippets\_forms_file_input.scss`
 * `inc\comment\comment-backend.php`
 * `inc\comment\comment-customizer.php`
 * `templates\comment\comment-form.php` - template for WP
 * `woocommerce-custom\comment\comment-form.php` - template for Woo
<br><br>


### Ajax load comments
<img src="https://raw.githubusercontent.com/chyvak1831/starter_img/master/screenshots/comment/13.jpg" alt="Comment - Break comments">

If to setup default WordPress setting 'Break comments into pages with' (and when amount of comments > then setup number) - on single page in comments section appears button 'Show more', by click on this button comments loads via ajax.  
Files:
 * `assets\js\modules\wp\comment\comment.js`
 * `inc\comment\comment.php`
 * `templates\comment\comment-section.php` - template for WP
 * `templates\comment\comment-item.php` - template for WP
 * `woocommerce-custom\comment\comment-section.php` - template for Woo
 * `woocommerce-custom\comment\comment-item.php` - template for Woo
<br><br>


### Ajax load comment image modal
Images in comments are clickable, by click loads image modal via ajax.  
Files:
 * `assets\js\modules\wp\comment\comment_modal_image.js`
 * `inc\comment\comment.php`
 * `templates\comment\comment-image-modal.php` - template for WP
 * `woocommerce-custom\comment\comment-image-modal.php` - template for Woo
<br><br>


### Ajax send comment
Send comment via ajax.  
Files:
 * `assets\js\modules\wp\comment\comment.js`
 * `inc\comment\comment-backend.php`
 * `templates\comment\comment-form.php` - template for WP
 * `woocommerce-custom\comment\comment-form.php` - template for Woo
<br><br>


### Validation
**Frontend validation** processed by html5 `checkValidity()` (file `assets\js\modules\wp\comment\comment.js`) in cooperation with bootstrap validation.  
**Backend validation** processed by default `$comment->get_error_message()` and in file `inc\comment\comment-backend.php` for catch custom errors (privacy, recaptcha, images, extended rating).  
Files:
 * `assets\js\modules\wp\comment\comment.js`
 * `inc\comment\comment-backend.php`
<br><br><br><br><br>




# Custom WooCommerce Reviews feature
WooCommerce Reviews feature extended by a few _cool_ features, each can be enabled/disabled in customizer `/wp-admin/customize.php` -> Starter Theme -> Comments.

### Extended rating
(woocommerce only feature)
<img src="https://raw.githubusercontent.com/chyvak1831/starter_img/master/screenshots/comment/since2.0.0/08.jpg" alt="Comment - Extended rating">

Extend default rating up to 3 separate ratings.  
**Default rating**: available to change by changing value in inputs `.js_rating_input` (`woocommerce-custom\comment\comment-form.php`).  
**Star item width**: because rating calculates by js - _it's require to know the width of each star_, by default it's 22px. If you need to change star item width - it's **require to update attribute** `data-elem_width="22"` (`woocommerce-custom\comment\comment-form.php`) for correct rating functional.  
Files:
 * ACF `Comment additional fields`
 * `assets\js\modules\woo\review.js`
 * `assets\scss\theme\woo\_rating.scss`
 * `assets\scss\theme\woo\_review.scss`
 * `inc\comment\comment-backend.php`
 * `inc\woocommerce\woocommerce-customizer.php`
 * `woocommerce-custom\comment\comment-form.php`
 * `woocommerce-custom\comment\comment-item.php`
 * `woocommerce-custom\global\rating.php`
<br><br>


### Low-rating popup
(woocommerce only feature)
<img src="https://raw.githubusercontent.com/chyvak1831/starter_img/master/screenshots/comment/since2.0.0/09.jpg" alt="Comment - Low-rating popup">

Display popup when low rating comment - low rating is < 4 by default (can be changed in attribute `data-minimum_rating="4"`, `woocommerce-custom\comment\comment-form.php`).  
Files:
 * `assets\js\modules\woo\review.js`
 * `assets\js\modules\wp\comment\comment.js`
 * `assets\scss\theme\woo\_review.scss`
 * `inc\woocommerce\woocommerce-customizer.php`
 * `woocommerce-custom\comment\comment-form.php`
<br><br>




# Code
* ACF: `Comment additional fields`
* js:
    * `assets\js\modules\wp\comment\comment.js` - validation, submit, load more
    * `assets\js\modules\wp\comment\comment_modal_image.js` - comment image modal
    * `assets\js\modules\wp\comment\fileuploader.js` - fileuploader
    * `assets\js\modules\woo\review.js` - rating, low-rating modal
* css:
    * `assets\scss\theme\components\_comment.scss` - comment
    * `assets\scss\theme\snippets\_forms_file_input.scss` - fileuploader
    * `assets\scss\theme\woo\_rating.scss` - rating
    * `assets\scss\theme\woo\_review.scss` - low-rating popup
* logic:
    * `inc\comment\comment-backend.php` - custom validations, save custom rating and images
    * `inc\comment\comment-customizer.php` - customizer settings.
    * `inc\comment\comment.php` - load comment, image comment modal
    * `inc\woocommerce\woocommerce-customizer.php` - customizer extended rating, low-rating modal
* tpl:
    * `templates\comment\comment-form.php` - comment form, template for WP
    * `templates\comment\comment-image-modal.php` - comment image modal, template for WP
    * `templates\comment\comment-item.php` - comment item, template for WP
    * `templates\comment\comment-section.php` - wrapper for comments and comment form, template for WP
    * `woocommerce-custom\comment\comment-form.php` - comment form, template for Woo
    * `woocommerce-custom\comment\comment-image-modal.php` - comment image modal, template for Woo
    * `woocommerce-custom\comment\comment-item.php` - comment item, template for Woo
    * `woocommerce-custom\comment\comment-section.php` - wrapper for comments and comment form, template for Woo
    * `woocommerce-custom\global\product-item.php` - rating/count comment in loops
    * `woocommerce-custom\global\rating.php` - rating template
    * `woocommerce-custom\single-image-modal.php` - single image modal
    * `woocommerce\single-product.php` - rating/comment on single, comments, comment form include
* dependence - recaptcha:
    * `assets\js\modules\wp\recaptcha.js` - recaptcha js
    * `inc\recaptcha.php` - recaptcha customizer and function