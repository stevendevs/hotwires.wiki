Hey guys this episode we're going to be talking about Hotwire.js and giving you an introduction on how to use it in your Rails applications.
Now Hotwire is a new approach to building reactive applications that are more server-side and HTML over the wire.
So we're going to be using this to build a Twitter clone just like everybody does in their examples.

So we can dive in by installing Hotwire for Rails.
First things first is you want to install the hotwire-rails gem.
So you can go into your application and run:

````
bundle add hotwire-rails

````

This is going to install turbo-rails and stimulus-rails.
Now stimulus-rails installs Stimulus JS in your asset pipeline so you can write your controllers without Babel and Webpack and all that stuff.
And then turbo-rails is basically the new version of Turbolinks.
It actually supports forms and more than just links like hrefs for GET requests.
So that's why it's called Turbo instead of just Turbolinks like it used to be — it's pretty much a replacement for that with more functionality.
So you use that in place of Turbolinks.

Now that that's installed, we want to run:


````
rails hotwire:install


````






































































