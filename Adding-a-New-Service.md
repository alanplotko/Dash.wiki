# Adding a New Service

Adding a new service means allowing users to obtain updates for and search across that service. This guide will give you some insight on what there is to configure and develop for a new service.

Note, your service will need a meaningful name for referencing across Dash. Be consistent. If you decide on "reddit" for a Reddit service, ensure that same name is used consistently across Dash. It may be all uppercase in some files or lowercase in others, but the name itself should not change.

## Configuring a New Service

### Setting Up Service Client IDs, Secrets...

Every service is likely to have a client ID/Secret pair or something along those lines for Dash to connect with it. You can add them in `Dash/config/settings.js` under 'SERVICES' using the consistent service name you've chosen in uppercase. Add the required keys and name the environment variables in a consistent format: DASH_[SERVICE NAME]_APP_[KEY NAME].

### Creating Service-specific Messages

In `Dash/config/messages.js`, you will find a series of messages that Dash uses to communicate with the user. If a user takes an action, we know one of the two occur: this action fails or succeeds as per the user's intentions. If it fails, is there an error? Did something crash? Dash can pull from these messages to help provide information for the user. Each service has its own set of messages under "ERROR" and "STATUS". The key is the service name in uppercase. Use existing messages for other services as a guide for what your service may need to use.

### Creating a Passport Strategy

Connecting with a new service requires a passport strategy in `Dash/config/passport.js`. Refer to Passport to see if a strategy for the service already exists where you can just install the package and easily set it up. If not, you'll need to build your own strategy. Two types of strategies exist: authentication and refresh. The former allows users to connect with the service and the latter allows Dash to refresh acquired access tokens to continue fetching updates.

### Setting Up Service Routes

Each service may have particular scopes for obtaining information. `Dash/config/service-routes.js` is used to generate common routes for services. For instance, Facebook has two information sources at the time of this guide update: groups and pages. We have two entries in "SETUP" that state:

- the service name
- the route for which that information is displayed on
- the message associated with a successful update on that information source
- the method to call when saving into MongoDB

If your service has a similar format, use `service-routes` to help in building your common routes.