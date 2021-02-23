Each of the files in xHV serve particular purposes and it's important to understand the directory layouts.

# Html, CSS and JavaScript (Views, Components)
## App.accdb
> This is the entry point to the app and contains all the VBA modules and the App form that make up the app.

### app\config\HandleViewErr.config.xml
> All the custom error codes for the framework are defined here.

### app\css\handleview.css
> Custom global CSS classes for xhv.  Gets imported by styles.css.

### app\css\styles.css
> Main stylesheet.  Imports other stylesheets.

### app\host\AppHost.html
>This is the HTML wrapper for the entire app.  Here is where you would define global JavaScript and CSS that will be used throughout the entire app.

### app\host\app.host.js
> Loaded in AppHost.html.  This is a global JS file.  Load functions here that will be in the global namespace

### app\images
> Directory for static images

### app\js\handleview\xhv-required.js
> Loaded in AppHost.html.  This file connects DOM elements to event handlers.

### app\js\handleview\xhv-helpers.js
> Loaded in AppHost.html.  Misc. xhv helper functions.

### app\js\handleview\xhv-init.js
> Disables browser right-click menu

### app\views\HomeView\home.view.html
> First component that gets rendered and inserted into the AppHost.html during the Render phase.

### app\views\HomeView\home.view.js
> JavaScript specifically for the HomeView.

#### app\views\Shared folder
> Components that can be reused in multiple views should be placed in this folder

### app\views\Shared\AppView\app.view.html
> Primary View that typically manages the header and footer along with header and side navigation components.

### app\views\Shared\BoostrapSubmitButtonView\BootstrapSubmitButton.view.html
> This component (view) is how Submit buttons can be intercepted and turned into simple events.  Uses Bootstrap for styling.

### app\views\Shared\BootrapSubmitButtonView\BootstrapSubmitButton.view.js
> This is the logic that validates the form and intercepts the POST action for a Submit button.

### app\views\Shared\TopBarView\topBar.view.html
> Optional header navigation component

# VBA files (Models and Controllers)
