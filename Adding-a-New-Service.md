Adding a new service means allowing users to obtain updates for and search across that service. This guide will give you some insight on what there is to configure and develop for a new service.

Note, your service will need a meaningful name for referencing across Dash. Be consistent. If you decide on 'reddit' for a Reddit service, ensure that same name is used consistently across Dash. It may be all uppercase in some files or lowercase in others, but the name itself should not change.

## Configuring a New Service

### Setting Up Service Client IDs, Secrets...

Every service is likely to have a client ID/Secret pair or something along those lines for Dash to connect with it. You can add them in `Dash/config/settings.js` under 'SERVICES' using the consistent service name you've chosen in uppercase. Add the required keys and name the environment variables in a consistent format: DASH_[SERVICE NAME]_APP_[KEY NAME].

### Creating Service-specific Messages

In `Dash/config/messages.js`, you will find a series of messages that Dash uses to communicate with the user. If a user takes an action, we know one of the two occur: this action fails or succeeds as per the user's intentions. If it fails, is there an error? Did something crash? Dash can pull from these messages to help provide information for the user. Each service has its own set of messages under 'ERROR' and 'STATUS'. The key is the service name in uppercase. Use existing messages for other services as a guide for what your service may need to use.

### Creating a Passport Strategy

Connecting with a new service requires a passport strategy in `Dash/config/passport.js`. Refer to Passport to see if a strategy for the service already exists where you can just install the package and easily set it up. If not, you'll need to build your own strategy. Two types of strategies exist: authentication and refresh. The former allows users to connect with the service and the latter allows Dash to refresh acquired access tokens to continue fetching updates.

### Setting Up Service Routes

Each service may have particular scopes for obtaining information. `Dash/config/service-routes.js` is used to generate common routes for services. For instance, Facebook has two information sources at the time of this guide update: groups and pages. We have two entries in 'SETUP' that state:

- the service name
- the route for which that information is displayed on
- the message associated with a successful update on that information source
- the method to call when saving into MongoDB

If your service has a similar format, use `service-routes` to help in building your common routes.

## Updating the user model

The user model in `Dash/models/user.js` needs an update to incorporate the new service. Follow the format of existing services where you have a lowercase key using the service name of your choosing with the following fixed values:

- acceptUpdates
- profileId
- accessToken
- refreshToken (if available)

You'll also need custom fields for the information sources you allow the user to get updates from.

## Adding Service Methods

### Defining Service Methods

In `Dash/models/services`, you have two files in addition to existing services: `common.js` and `handlers.js`. Use `common.js` to iterate across common methods if your service uses similar methods. Use `handlers.js` to add common methods that get invoked throughout your service. Exclusive service methods go into `[Service Name].js` in the same folder.

Common service methods that should be implemented:

- `add[Service Name]`
    - This method is invoked when the user connects to the service, ensuring the service is not already set up.
- `remove[Service Name]`
    - This method is invokved when the user disconnects from the service, ensuring the service is not already disconnected. It deauthorizes the app from Dash and deletes associated service information from the user information stored in MongoDB such that it is not possible to tell that the user ever connected to the service in the past.
- `get[Service Name]Content`
   - This method is invoked recursively to fetch the available content across multiple pages under the selected information source for which the user can configure what parts they want to get updates for (e.g. for YouTube, the user can get updates for subscriptions' videos, and this method would get the user's available subscriptions for which they can select the ones they want updates for).
- `setUp[Service Name][Content Name]`
    - This method is invoked to set up the page for where they can select the parts they want updates for (e.g. for YouTube, the user can get updates for subscriptions' videos, and this method would pull the subscriptions to show to the user for selection. This method calls `get[Service Name]Content` and will get the entirety of the content to show the user for selection.

### Routing Service Methods

All of the defined methods from the previous section need to have an explicit route in the app defined. These routes live in `Dash/routes/services`. Your service may use `common.js` for iterating over multiple services to build common routes. Your service may use `handlers.js` for common routes that your service may contain. Exclusive routes live in `[Service Name].js`. Sounds familiar? This naming convention (i.e. common, handlers, etc.) is consistent across Dash.

## Building Service Views

In `Dash/views`, you'll find various views, some with [Service Name] as a prefix, followed by '-setup'. Be consistent creating views for your service. The setup page should be named as `[Service Name]-setup.pug`. We use pug (formerly Jade) for building views. If you require other pages besides the setup page, follow the format of `[Service Name]-[Page Name]`. In the future, this will likely be reorganized into separate service folders. Don't use uppercase letters in the view filenames. Just remember to be consistent - look at existing filenames as reference.

## Finalizing Service Inclusion

To finalize incorporating the new service into Dash, require all of the routes in the app. It will probably look something like this: `require('./routes/services/[Service Name]')(app, passport, isLoggedIn);`

## Adding Service Tests

All service methods need tests. Any new methods you introduce need tests. Run `npm test` to see test coverage and use the generated coverage report to help find what your current tests aren't covering.