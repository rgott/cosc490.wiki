Please add environment variable `LOCAL_SECRET_KEY_BASE` to the development system otherwise a **random secret key** will be assigned

### Cookie and session issues with **random secret keys**
Each time the rails server loads a new secret key is set in the `/config/environment.rb` file. This will not allow cookies or sessions to be transferred or validated between rails server restarts. To change this functionality set the `LOCAL_SECRET_KEY_BASE` environment variable to a static random key.



Inspiration for setting secret token http://daniel.fone.net.nz/blog/2013/05/20/a-better-way-to-manage-the-rails-secret-token/