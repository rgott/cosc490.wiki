### Want to access all pages of the app without having to log in?

Since `bcrypt` is now installed users must login to see all pages of the application. To remove this in the application folder under the file `/app/controllers/application_controller.rb` navigate to authorize. Comment out the body of the method with the comment symbol `#` or select the body and press `ctrl + /` to comment the section.


**Please note: only comment out the method body not the method definition.**