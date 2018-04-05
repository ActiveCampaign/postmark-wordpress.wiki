Welcome to the postmark-wordpress wiki! Here, we'll show a couple of more advanced integrations you can do with the wordpress plugin.

#### Capture the result of the last successful send:

```
//define a callback for the result of a send to wp_mail.
function postmark_send_callback($response, $headers) {
 //handle the response from the wp_mail request.
}

//register this
$priority = 0;
$callback_args_count = 2;
add_action('postmark_response', my_postmark_callback, $priority, $callback_args_count);
```

#### Capture the last error from the plugin:

```
//define an callback when for when wp_mail produces an error.
function postmark_error_callback($response, $headers) {
 //handle the response from the wp_mail request.
}

//register this
$priority = 0;
$callback_args_count = 2;
add_action('postmark_error', postmark_error_callback, $priority, $callback_args_count);
```