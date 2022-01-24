Welcome to the PrettySecureApp wiki!


## What Is the AuthenticationManager?
Simply put, the AuthenticationManager is the main strategy interface for authentication.
If the principal of the input authentication is valid and verified, AuthenticationManager#authenticate returns an Authentication instance with the  authenticated flag set to true. Otherwise, if the principal is not valid, it will throw an AuthenticationException. For the last case, it returns null if it can't decide.
ProviderManager is the default implementation of AuthenticationManager. It delegates the authentication process to a list of AuthenticationProvider instances.
We can set up global or local AuthenticationManager if we extend WebSecurityConfigurerAdapter. For a local AuthenticationManager, we could override configure(AuthenticationManagerBuilder).
AuthenticationManagerBuilder is a helper class that eases the set up of UserDetailService, AuthenticationProvider, and other dependencies to build an AuthenticationManager.
For a global AuthenticationManager, we should define an AuthenticationManager as a bean.

 ## Why the AuthenticationManagerResolver?
AuthenticationManagerResolver lets Spring select an AuthenticationManager per context. It's a new feature added to Spring Security in version 5.2.0:

public interface AuthenticationManagerResolver<C> {
    AuthenticationManager resolve(C context);
}
AuthenticationManagerResolver#resolve can return an instance of AuthenticationManager based on a generic context. In other words, we can set a class as the context if we want to resolve the AuthenticationManager according to it.
Spring Security has integrated the AuthenticationManagerResolver in the authentication flow with HttpServletRequest and ServerWebExchange as the context.
