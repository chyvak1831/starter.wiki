Starter uses recaptcha v2.  
Google recaptcha keys are required and available to setup in `Customizer->Recaptcha`.
<details><summary>Show screenshot</summary>
 <img src="https://raw.githubusercontent.com/chyvak1831/starter_img/master/screenshots/recaptcha/since2.0.0/recaptcha.jpg" alt="Recaptcha">
</details>

Please notice: **recaptcha loads lazyload** when user starts to interact with form (for avoid influence on pagespeed).
<br><br><br>



### How to add recaptcha  
**Frontend of recaptcha** is universal for all forms, just add these **2 lines of markup to each of your form** where you need recaptcha:
```php
<div class="g-recaptcha" data-g_recaptcha data-callback="starterRecaptchaCallback" data-recaptcha_public_key="<?php echo esc_attr( get_theme_mod( 'public_recaptcha_key' ) ); ?>"></div>
<div class="invalid-feedback"><?php esc_html_e( 'This field is required.', 'starter' ); ?></div>
```
The same can be done using function `starter_recaptcha_markup()` from file `inc\recaptcha.php`.  
**Backend validation of recaptcha** is located into file `inc\recaptcha.php`.
<br><br><br>



### WooCommerce
Recaptcha markup for woocommerce review added in file `woocommerce-custom\comment\comment-form.php`.  
Recaptcha markup and run validation function added for woocommerce pages login/register/lostpassword in file `inc\woocommerce\woocommerce.php`.
<br><br><br>



### Code
 * js: `assets\js\modules\wp\recaptcha.js` - load recaptcha on click, render, front validation
 * logic: `inc\recaptcha.php` - backend validation function of recaptcha
 * tpl: `templates\comment\comment-form.php` - recaptcha template for WP comment

#### Comment
 * js: `assets\js\modules\comment.js` - add class is-invalid when recaptcha invalid (when came from backend) and reset recaptcha
 * logic: `inc\comment\comment-backend.php` - run backend validation recaptcha function
 * tpl: `woocommerce-custom\comment\comment-form.php` - recaptcha template for Woo review