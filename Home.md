Welcome to the postmark-wordpress wiki! Here, we'll show a couple of more advanced integrations you can do with the wordpress plugin.

#### Capture the last error from the plugin:

```
function my_postmark_callback($response, $headers) {
 //handle the error
}

add_action( 'postmark_error',my_postmark_callback, 0, 2);

```