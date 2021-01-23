Starter uses recaptcha v2.  
Google recaptcha keys are required and available to setup in `Customizer->WooCommerce->Google recaptcha keys`. 

Please notice: **recaptcha loads lazyload** when user starts to interact with form for avoid influence on pagespeed.
<br><br><br>



### How to add recaptcha  
Frontend of recaptcha is universal for all forms.  
1. Add recaptcha minimum required markup:
```php
      <div class="g-recaptcha" data-callback="recaptchaCallback" data-recaptchapublickey="<?php echo esc_attr( get_theme_mod( 'public_recaptcha_key' ) ); ?>"></div>
      <div class="invalid-feedback"><?php esc_html_e( 'This field is required.', 'starter' ); ?></div>
```   
2. Add class `js_form_with_recaptcha` to parent of repcatcha (which you added just above).
<br><br><br>



### Recaptcha for comment form
<img src="https://github.com/chyvak1831/starter_img/blob/master/comment/11.jpg?raw=true" alt="Comment - Recaptcha"> 

Block sending comment without passing a recaptcha.  
<br><br><br>



### Code
 * logic: `inc\recaptcha.php`
 * js: `assets\js\modules\recaptcha.js`.

#### Comment code
 * logic: `inc\woocommerce\comment\comment-backend.php`
 * tpl: `woocommerce-custom\comment\comment-form.php`
 * js: `assets\js\modules\comment.js`