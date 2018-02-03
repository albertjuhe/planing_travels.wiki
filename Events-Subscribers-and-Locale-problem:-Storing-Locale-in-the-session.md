## Problem: Store the locale in the session

1) Store the locale. 
   See if the locale is in the routing, if it is we store in the session
   If no in the routing we store the default locale
1) After login we evaluate the user locale and redirect, if is necessary to a new locale

## 1. Store the Locale

This application will be multilanguage, for ths reason we need to deal with locales. 
We want to store the locale in the session and use it on subsequent requests.
Sticky locale (https://symfony.com/doc/current/session/locale_sticky_session.html])
We want to trigger the event as a first thing in the application.

## Creating a EventSubscriber

Firts of all we create a folder (if not exists) in our project.

```
travel\src\EventSubscriber
```
and we create the event subscriber class that we call LocaleSubscriber (the same as the documentation).
After creating it we add the class to the services:
```
# config/services.yaml
services:
     App\EventSubscriber\LocaleSubscriber:
        arguments: ['%kernel.default_locale%']   
```

When we create a subscriber, in this case LocaleSubscriber, it can be subscribed to a diferent events, in the example we have:

```php
public static function getSubscribedEvents()
    {
        return array(
            KernelEvents::REQUEST => array(array('onKernelRequest', 15)),
        );
    }
```
Each time that the event  KernelEvents::REQUEST ocurs the function onKernelRequest is executed.

Symfony have several KernelEvents defined:
1.  REQUEST = 'kernel.request'
    The REQUEST event occurs at the very beginning of request dispatching.
1.  EXCEPTION = 'kernel.exception'
    The EXCEPTION event occurs when an uncaught exception appears.
1.  VIEW = 'kernel.view'
    The VIEW event occurs when the return value of a controller is not a Response instance.
1.  CONTROLLER = 'kernel.controller'
    The CONTROLLER event occurs once a controller was found for handling a request.
1.  CONTROLLER_ARGUMENTS = 'kernel.controller_arguments';
    The CONTROLLER_ARGUMENTS event occurs once controller arguments have been resolved.
1.  RESPONSE = 'kernel.response'
    The RESPONSE event occurs once a response was created for replying to a request.
1.  TERMINATE = 'kernel.terminate'
    The TERMINATE event occurs once a response was sent.
1.  FINISH_REQUEST = 'kernel.finish_request';The FINISH_REQUEST event occurs when a response was generated for a request.
  
## 2. Store locale after Login and redirect to your locale

We have to interact versus the SecurityEvents::INTERACTIVE_LOGIN
The INTERACTIVE_LOGIN event occurs after a user has actively logged into your website. It is important to distinguish this action from  non-interactive authentication methods, such as:
        - authentication based on your session.
        - authentication using a HTTP basic or HTTP digest header.

We have too SecurityEvents::INTERACTIVE_LOGIN
The SWITCH_USER event occurs before switch to another user and before exit from an already switched user.

We will create a subscriber for the INTERACTIVE_LOGIN, after login we will get the locale and set it in the session, this will be done from the  onInteractiveLogin function.

```php
<?php
namespace App\EventSubscriber;

use Symfony\Component\EventDispatcher\EventSubscriberInterface;
use Symfony\Component\HttpFoundation\Session\SessionInterface;
use Symfony\Component\Security\Http\Event\InteractiveLoginEvent;
use Symfony\Component\Security\Http\SecurityEvents;

class UserLocaleSubscriber implements EventSubscriberInterface
{
    private $session;

    public function __construct(SessionInterface $session)
    {
        $this->session = $session;
    }

    public function onInteractiveLogin(InteractiveLoginEvent $event)
    {
        $user = $event->getAuthenticationToken()->getUser();
        $request = $event->getRequest();

        if (null !== $user->getLocale()) {
            $this->session->set('_locale', $user->getLocale());
            $request->attributes->set('_locale',$user->getLocale());
        }
    }

    public static function getSubscribedEvents()
    {
        return array(
            SecurityEvents::INTERACTIVE_LOGIN => array(array('onInteractiveLogin', 15)),
        );
    }
}
```