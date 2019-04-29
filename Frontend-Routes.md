Our components are organized as follows:
* `Root`
  * `App`
    * `Channel_bar`
    * `Message_bar`
    * `Message_window`

the following routes, defined in App will render components on the page:
* `/`
  * `splash`
    * `/login`
      * `session_form`
    * `/signup`
      * `session_form`
  * `/channel/name`
    * `channelFeed`
    * `messageForm`
    * `editMessage`
    
