After installing AuthKit, you need to import it's client implementations:

```
#import <AuthKit/AKFacebook.h>
#import <AuthKit/AKTwitter.h>
```

*If you choose to import <AuthKit/AuthKit.h> this will use all available login sources and should be avoided.*

### Password Based Authentication

If you are be using only password based authentication services, all you need to do is a new instance of it's appropriate client (does not matter where). See the example below:

```
AKGitHubClient *github = [[AKGitHubClient alloc] initWithClientID:@"<CLIENT_ID>" clientSecret:@"<CLIENT_SECRET>" scopes:@[ AKGitHubScopeUser, AKGitHubScopeRepo ] note:@"Test"];
```

When you want the user to login, just call the login function:

```
[github loginWithUsername:username password:password success:^(id user) { ... } failure:^(id object, NSError *error) { ... }];
```

### OAuth Based Authentication

With OAuth Based Services certain calls must be handled manually:
- Application Launch Options (`NSDictionary` provided by `application:didFinishLaunchingWithOptions`) need to be redirected to specific login service,
- Application to active state must be redirected to login service (`applicationDidBecomeActive:` method),
- Application opened by URL must be redirected to login service (`application:openURL:sourceApplication:annotation` method).

While every login service implementation supports this, the recommeded way is to use `AKClientManager` shared instance. See the example below:

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    AKFacebookClient *facebook = [[AKFacebookClient alloc] initWithPermissions:@[ AKFacebookPermissionPublicProfile, AKFacebookPermissionEmail ]];

    // Register Facebook client with client manager
    [[AKClientManager sharedManager] addLoginSource:facebook];
    
    [[AKClientManager sharedManager] setupWithLaunchOptions:launchOptions];

    return YES;
}

- (void)applicationDidBecomeActive:(UIApplication *)application {
    [[AKClientManager sharedManager] handleDidBecomeActive];
}

- (BOOL)application:(UIApplication *)application openURL:(NSURL *)url sourceApplication:(NSString *)sourceApplication annotation:(id)annotation {
    return [[AKClientManager sharedManager] handleURL:url sourceApplication:sourceApplication annotation:annotation];
}

@end

```

### User interface

AuthKit provides a login screen out of the box and is implemented by `AKAuthViewController` class. The class needs at least one login source (instance of an object that implements `AKLoginSource` protocol) to be used. View controller dynamically adapts to login source and supports both `AKOAuthLoginSource` and `AKPasswordLoginSource` clients. Logging into multiple services at the same time is also supported.

To use the `AKAuthViewController` in your application, you need to implement `AKAuthViewControllerDelegate`, which will notify you when login procedure is finished:

```
{
   ...
   AKAuthViewController* authVC = [[AKAuthViewController alloc] init];
   authVC.delegate = self;
   ...
}

- (void)authViewControllerDidFinish:(AKAuthViewController *)authViewController
{
    ...
}
```

Check `AKAuthViewController.h` file for properties and other methods.

### Adding custom login source

It would be great if you could add your own private login source to already existing services. To do this, you must implement either `AKPasswordLoginSource` or `AKOAuthLoginSource` protocols. You can do this yourself or you can start by subclassing `AKPasswordClient` or `AKOAuthClient` classes. The difference is that `AKOAuthClient` should be able to login without any username or password and thus provide custom UI, such as web view or redirect to another app (or Safari). The navigation is supported if `AKClientManager` is correctly implemented (see OAuth Based Authentication above) in class that implements `UIApplicationDelegate`.

# Advanced

If you wish to learn more about AuthKit [Architecture](https://github.com/Legoless/AuthKit/wiki/Architecture) or see more examples, open and play with the bundled Demo application.