### Nginx
```php
```
### Include Css/Js
```php
/* MOVE SCRIPTS & CSS TO BOTTOM AND TOP */
add_action( 'wp_enqueue_scripts', 'my_theme_js');
function my_theme_js() {
   remove_action('wp_head', 'wp_print_scripts');
   remove_action('wp_head', 'wp_print_head_scripts');
   remove_action('wp_head', 'wp_enqueue_scripts');

   wp_register_script('my-jsscript', get_stylesheet_directory_uri() . '/js/sample.js', array('jquery'),'1.0',true);
   wp_localize_script('my-jsscript', 'ajaxUrl', array(
      'ajax_url' => admin_url('admin-ajax.php')
   ));

   add_action('wp_footer', 'wp_print_scripts');
   add_action('wp_footer', 'wp_enqueue_scripts');
   add_action('wp_footer', 'wp_print_head_scripts');

   wp_enqueue_script('my-jsscript');
}
```
### Actions
```php
/* CHANGE LOGIN LOGO */
function my_login_logo() { 
?>
    <style type="text/css">
        #login h1 a, .login h1 a {
            background-image: url('');
  height:200px;
  width:200px;
  background-size: 200px 200px;
  background-repeat: no-repeat;
         padding-bottom: 10px;
        }
    </style>
<?php }
add_action( 'login_enqueue_scripts', 'my_login_logo' );
```
### Filter
```php
 function wrong_login() {
 return 'Wrong username or password.';
 }
 add_filter('login_errors', 'wrong_login');
```
### ShortCode
```php
function demo_shortcode() { 
  $string = '<script>alert('Hello World');</script>';
return $string; 
}
add_shortcode('my_alert_code', 'demo_shortcode'); 
// Call shortcode this way [my_alert_code]
```
### Ajax
```php

jQuery(document).ready(function($) {
  $('#my-button').on('click', function() {
    $.ajax({
      url: ajax_localize.ajax_url, // Provided by WordPress
      type: 'POST',
      data: {
        action: 'call_custom_action',
        test_data: 'Hello World'
      },
      success: function(response) {
        console.log('Response:', response);
      }
    });
  });
});
```
```php
//functions.php

function enqueue_ajax_script() {
  wp_enqueue_script('ajax-script', get_template_directory_uri() . '/js/script.js', ['jquery'], null, true);

  wp_localize_script('ajax-script', 'ajax_localize', [
    'ajax_url' => admin_url('admin-ajax.php')
  ]);
}
add_action('wp_enqueue_scripts', 'enqueue_ajax_script');
```
```php
//functions.php

function my_custom_ajax() {
  $data = $_POST['test_data'];
  echo "Data : " . esc_html($data);
  wp_die();
}
add_action('wp_ajax_call_custom_action', 'my_custom_ajax'); //logged-in users
add_action('wp_ajax_nopriv_call_custom_action', 'my_custom_ajax'); //guests
```