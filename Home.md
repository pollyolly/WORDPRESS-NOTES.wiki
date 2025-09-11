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