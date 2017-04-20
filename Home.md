Goals
* Receive and parse HTTP requests from the user
* Process request and return responses
   * Static files
       * Files on the web server that do not change
           * Image
           * HTML
           * CSS
           * Javascript
   * Dynamic application logic
       * Choose a custom ruby function to execute based on received
           * URL path (e.g. /login, /logout)
           * HTTP method (e.g. GET, POST, etc.)