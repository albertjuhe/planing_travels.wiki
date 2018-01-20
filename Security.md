# Validation with Symfony 4

We will try to follow the best practices in symfony 4.

Kind of validation that we would like to implement:
1. Private area /private
1. Backoffice area /admin

## Creating User for validation 1

Firts of all, we decide aginst which we will validate:
https://symfony.com/doc/current/security.html#security-user-providers

Initially, after install syfmfony, security.yaml, in symfony 4 this file is in config/packages, after installing the security package, it contains:

```php
# config/package/security.yaml
security:
   providers:
       in_memory:
           memory: ~
   firewalls:
       dev:
           pattern: ^/(_(profiler|wdt)|css|images|js)/
           security: false
       main:
           anonymous: ~
```

We want to change it depending on the validation, there are 3 types of authetication:

* HTTP basic authentication: We will use for admin back office (/admin)
* Login form (/private): We will use for registered users
* API token: We will use for recovery password and for the REST api validation


## HTTP basic authetication

Back office validation.

First we create the main dashboard page:

Adding the main admin file to the routing:

```php
administration:
  path: /admin
  defaults: {_controller: AppBundle:Admin:index}
```

Creating the admin main page controller:

```php
<?php
namespace AppBundle\Controller;

use Sensio\Bundle\FrameworkExtraBundle\Configuration\Route;
use Symfony\Bundle\FrameworkBundle\Controller\Controller;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;

class AdminController extends Controller
{
  public function indexAction() {
      return new Response('<html><body><h1>Administracio</h1><h2>Wellcome!!!</h2></body></html>');
  }
}
```
Now its time to configure Security.yaml for this type of authentication:

http activation:

```php
admin:
   pattern: ^/admin
   http_basic: ~
```

Access control: Only the user with ROLE_ADMIN can access.

```php
access_control:
   # require ROLE_ADMIN for /admin*
   - { path: ^/admin, roles: ROLE_ADMIN }
```

If we try to acces to this http://localhost/travelexperience3/web/app_dev.php/admin the system says not Allowed.

For this example the user will be stored in memory (hardcoded in the file).

Configuration:

First we configure the provider:

```php
providers:
  in_memory:
      memory:
        users:
           ajuhe:
              password: albert
              roles: 'ROLE_ADMIN'
```

This doens't work, because the system needs to know how to read the password (is encrypted?, is plain text?..), this information is in the encoder.

```php
encoders:
  Symfony\Component\Security\Core\User\User: plaintext
```

Is better to wotk with bcrypt codification:

```php
Symfony\Component\Security\Core\User\User:
   algorithm: bcrypt
   cost: 12
```

The password is hard-coded for this reason we have to encrypt the password via command line:

```php
php bin/console security:encode-password
```

The command line give us the password encrypted, we will add the password reveived in the password line of our provider, in this case in_memory provaider:

```php
providers:
  in_memory:
      memory:
        users:
           ajuhe:
              password: $2y$12$tUM62vsQxwpMeF0IwAE.3ObUpImfVC224et5cvhduwgpk.MWsMtE2
              roles: 'ROLE_ADMIN'
```

User ajuhe with encrypted password albert.

### Authorization

Restric cces to a diferent resources: URL, objects and calls.

There is two ways to restrict acces:

1.With acces_control (https://symfony.com/doc/current/security/access_control.html): 
Securing URL patterns, in this case we restric the acces to the /admin.

```php
access_control:
       # require ROLE_ADMIN for /admin*
       - { path: ^/admin, roles: ROLE_ADMIN }
```

2) Without acces_control directly inside the code 
Securing Controllers and other Code, for example:

```php
class AdminController extends Controller
{
  public function indexAction() {
      $this->denyAccessUnlessGranted('ROLE_ADMIN', null, 'Unable to access this page!');
      return new Response('<html><body><h1>Administracio</h1><h2>Wellcome!!!</h2></body></html>');
  }
}
```

If doesn't matter the role and I only would know if is authenticated, is very simple:

```php
class AdminController extends Controller
{
  public function indexAction() {
      if (!$this->get('security.authorization_checker')->isGranted('IS_AUTHENTICATED_FULLY')) {
          throw $this->createAccessDeniedException();
      }
  }
}
```

Once validated we can get the user:
```
$user = $this->getUser();
```
```php
class AdminController extends Controller
{
  public function indexAction() {
      if (!$this->get('security.authorization_checker')->isGranted('IS_AUTHENTICATED_FULLY')) {
          throw $this->createAccessDeniedException();
      }
      $user = $this->getUser();
      return new Response('<html><body><h1>Administracio</h1><h2>Wellcome '.$user->getUsername().' !!!</h2></body></html>');
  }
}
```

### Logout

Usually, you'll also want your users to be able to log out. The firewall can handle this automatically for you when you activate the logout config parameter in the security firewall:

```php
 main:
   anonymous: ~
   provider: db_users
   form_login:
      login_path: private_login
      check_path: /login_check
      default_target_path: /private
   logout:
      path: /logout
      target: /
```

Next, you'll need to create a route for this previous URL logout (but not a controller)
```php
login_check:
    path: /login_check
logout:
    path: /logout
```

## Authentication with database User

For this purpose we use UserInterface.

```php
use Symfony\Component\Security\Core\User\UserInterface;  
```

We have to create a new entity User, will be the user provider,  that implements the Userinterface, create the Entity folder and we add a new User class , the same as the documentation [https://symfony.com/doc/current/security/custom_provider.html]:

```php
<?php

namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;
use Symfony\Component\Validator\Constraints as Assert;
use Symfony\Bridge\Doctrine\Validator\Constraints\UniqueEntity;
use Symfony\Component\Security\Core\User\UserInterface;


/**
 * @ORM\Table(name="users")
 * @ORM\Entity(repositoryClass="App\Repository\UserRepository")
 * @Assert\GroupSequence({"User", "Strict"})
 * @UniqueEntity(fields="email", message="Email already taken")
 * @UniqueEntity(fields="username", message="Username already taken")
 */
class User implements UserInterface, \Serializable
{
    /**
     * @ORM\Column(type="integer")
     * @ORM\Id
     * @ORM\GeneratedValue(strategy="AUTO")
     */
    private $id;
    /**
     * @ORM\Column(type="string", length=25, unique=true)
     * @Assert\NotBlank()
     */
    private $username;
    /**
     * @Assert\NotBlank()
     * @Assert\Length(max=4096)
     */
    private $plainPassword;
    /**
     * The below length depends on the "algorithm" you use for encoding
     * the password, but this works well with bcrypt.
     *
     * @ORM\Column(type="string", length=64)
     */
    private $password;
    /**
     * @ORM\Column(type="string", length=255, unique=true)
     * @Assert\NotBlank()
     * @Assert\Email()
     */
    private $email;
    /**
     * @ORM\Column(name="is_active", type="boolean")
     */
    private $isActive;
    /**
     * @var DateTime $createdAt
     * @ORM\Column(name="createdAt",type="datetime")
     */
    protected $createdAt;
    /**
     * @var DateTime $updatedAt
     * @ORM\Column(name="updatedAt",type="datetime")
     */
    protected $updatedAt;
    /**
     * @var DateTime $lastLogin
     * @ORM\Column(name="last_login",type="datetime",nullable=true)
     */
    protected $lastLogin;
    /**
     * @var string $locale
     * @ORM\Column(name="locale",type="string", length=100)
     */
    protected $locale;
    /**
     * @ORM\Column(name="first_name",type="string", length=100,nullable=false)
     * @Assert\NotBlank()
     */
    private $firstName;
    /**
     * @ORM\Column(name="last_name",type="string", length=100,nullable=false)
     * @Assert\NotBlank()
     */
    private $lastName;
    public function __construct()
    {
        $this->isActive = true;
        $this->updatedAt = new \DateTime;
        $this->createdAt = new \DateTime;
        $this->locale = 'en';
        // may not be needed, see section on salt below
        // $this->salt = md5(uniqid('', true));
    }
    /**
     * @Assert\IsTrue(message = "Password must be diferent than Firstname and Username", groups={"Strict"})
     */
    public function isPasswordCorrect()
    {
        return ($this->firstName !== $this->plainPassword && $this->username !== $this->plainPassword);
    }
    public function getUsername()
    {
        return $this->username;
    }
    public function getSalt()
    {
        // you *may* need a real salt depending on your encoder
        // see section on salt below
        return null;
    }
    public function getPassword()
    {
        return $this->password;
    }
    public function getRoles()
    {
        return array('ROLE_USER');
    }
    public function eraseCredentials()
    {
    }
    /** @see \Serializable::serialize() */
    public function serialize()
    {
        return serialize(array(
            $this->id,
            $this->username,
            $this->password,
            // see section on salt below
            // $this->salt,
        ));
    }
    /** @see \Serializable::unserialize() */
    public function unserialize($serialized)
    {
        list (
            $this->id,
            $this->username,
            $this->password,
            // see section on salt below
            // $this->salt
            ) = unserialize($serialized);
    }
    /**
     * Get id
     *
     * @return integer
     */
    public function getId()
    {
        return $this->id;
    }
    /**
     * Set username
     *
     * @param string $username
     *
     * @return User
     */
    public function setUsername($username)
    {
        $this->username = $username;
        return $this;
    }
    /**
     * Set password
     *
     * @param string $password
     *
     * @return User
     */
    public function setPassword($password)
    {
        $this->password = $password;
        return $this;
    }
    /**
     * Set email
     *
     * @param string $email
     *
     * @return User
     */
    public function setEmail($email)
    {
        $this->email = $email;
        return $this;
    }
    /**
     * Get email
     *
     * @return string
     */
    public function getEmail()
    {
        return $this->email;
    }
    /**
     * Set isActive
     *
     * @param boolean $isActive
     *
     * @return User
     */
    public function setIsActive($isActive)
    {
        $this->isActive = $isActive;
        return $this;
    }
    /**
     * Get isActive
     *
     * @return boolean
     */
    public function getIsActive()
    {
        return $this->isActive;
    }
    /**
     * Set createdAt
     *
     * @param \DateTime $createdAt
     *
     * @return User
     */
    public function setCreatedAt($createdAt)
    {
        $this->createdAt = $createdAt;
        return $this;
    }
    /**
     * Get createdAt
     *
     * @return \DateTime
     */
    public function getCreatedAt()
    {
        return $this->createdAt;
    }
    /**
     * Set updatedAt
     *
     * @param \DateTime $updatedAt
     *
     * @return User
     */
    public function setUpdatedAt($updatedAt)
    {
        $this->updatedAt = $updatedAt;
        return $this;
    }
    /**
     * Get updatedAt
     *
     * @return \DateTime
     */
    public function getUpdatedAt()
    {
        return $this->updatedAt;
    }
    /**
     * Set lastLogin
     *
     * @param \DateTime $lastLogin
     *
     * @return User
     */
    public function setLastLogin($lastLogin)
    {
        $this->lastLogin = $lastLogin;
        return $this;
    }
    /**
     * Get lastLogin
     *
     * @return \DateTime
     */
    public function getLastLogin()
    {
        return $this->lastLogin;
    }
    /**
     * Set locale
     *
     * @param string $locale
     *
     * @return User
     */
    public function setLocale($locale)
    {
        $this->locale = $locale;
        return $this;
    }
    /**
     * Get locale
     *
     * @return string
     */
    public function getLocale()
    {
        return $this->locale;
    }
    public function getPlainPassword()
    {
        return $this->plainPassword;
    }
    public function setPlainPassword($password)
    {
        $this->plainPassword = $password;
    }
    /**
     * Set firstName
     *
     * @param string $firstName
     *
     * @return User
     */
    public function setFirstName($firstName)
    {
        $this->firstName = $firstName;
        return $this;
    }
    /**
     * Get firstName
     *
     * @return string
     */
    public function getFirstName()
    {
        return $this->firstName;
    }
    /**
     * Set lastName
     *
     * @param string $lastName
     *
     * @return User
     */
    public function setLastName($lastName)
    {
        $this->lastName = $lastName;
        return $this;
    }
    /**
     * Get lastName
     *
     * @return string
     */
    public function getLastName()
    {
        return $this->lastName;
    }
}

```

We add more properties that will be used in the travelExperience project:

```php
protected $createdAt;

protected $updatedAt;

protected $lastLogin;
```
Later we will add more properties and methods, for example for manage ROLES, currently ROLE is hardcoded, so it's allways ROLE_USER.

### Why serialize the User entity ###

Once the user is logged in, the entire User object is serialized into the session. Every time that a request happend the system executes the refreshUser() and compare the current user with the deserialized User, if its not equal the user is logout.

### Repository ###

If we put this code it will not work for us because in the header we are referring to a file that does not exist yet: repositoryClass = "App\Repository\UserRepository". This class is not necessary but is a good practice.
In this EntityRepository we store the User Queries.

Now, we create it empty, later we will fill with queries methods.

```php
<?php

namespace App\Repository;

use App\Entity\User;
use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
use Symfony\Bridge\Doctrine\RegistryInterface;

class UserRepository extends ServiceEntityRepository
{
    public function __construct(RegistryInterface $registry)
    {
        parent::__construct($registry, User::class);
    }

}

```

### Annotations in the entity User

Taking the user Entity as example, we can find the following annotations:

####  UniqueEntity

Validates that a particular field (or fields) in a Doctrine entity is (are) unique. This is commonly used, for example, to prevent a new user to register using an email address that already exists in the system.

```php
@UniqueEntity(fields="email", message="Email already taken")
@UniqueEntity(fields="username", message="Username already taken")
```
#### IsTrue

Validate using a method.

```php
 /**
   * @Assert\IsTrue(message = "Password must be diferent than Firstname and Username", groups={"Strict"})
 */
 public function isPasswordCorrect()
 {
     return ($this->firstName !== $this->plainPassword && $this->username !== $this->plainPassword);
 }
```
#### GroupSequence

Determine in which order the User will be validated, with constraints grouped.
Firts the User (same as defoult group) Group will be validated if all is correct the next group stric will be the next.

In our case the last validation will be isPasswordCorrect, because is in the Stric group. 

* @Assert\GroupSequence({"User", "Strict"})

### Creating entities

```
> php  bin/console make:entity User
``` 
Add to database
```
php bin/console doctrine:migrations:diff
php bin/console doctrine:migrations:migrate
```

Salt It is a random number of digits that is added to the hash either at the beginning or at the end.

Now that we have the created user we can use it for authentication, to do this I have to go to the security file and follow the next steps:
1. Define the encoding for our Userprovider (App \ Entity \ User) and how to encrypt it (bcrypt)
1. Create UserProvider: Entity with which we validate and which fields we will use for validate in our case email
1. Finally, we define in our firewall which provider we will use.

In order to work with users of the database, we will create a form that allows users to register and sign in. 

### Creating Login Form

First, we enable the form login inside the firewall (form_login).

```php
main:
    anonymous: ~
    provider: db_users
    form_login:
      login_path: private_login
      check_path: /login_check
      default_target_path: /private
    logout:
       path: /logout
       target: /
```

We will validate using the route login_check and the login form will be defined with the private_login route.
The login check in symfony 3 makes it automatic and we simply have to call it in the login form:
```
<form action="{{ path('login_check') }}" method="post">
```
Routing definition:

```php
login_check:
    path: /login_check
```

Now we have to create the controller, we add it in the securityController, so we have everything organized.
The route isn't in the routing.yaml is added as annotation

```php
 /**
     * @Route("/{_locale}/login", name="private_login")
     */
    public function login(Request $request, AuthenticationUtils $authUtils)
    {
        // get the login error if there is one
        $error = $authUtils->getLastAuthenticationError();
        // last username entered by the user
        $lastUsername = $authUtils->getLastUsername();

        return $this->render('security/login.html.twig', array(
            'last_username' => $lastUsername,
            'error' => $error,
        ));
    }
```
Now we have to create the twig file with the form for login:

```twig
{% extends 'default/index.html.twig' %}

{% block title %}Sign In{% endblock %}

{% block css %}
    <link href="{{ asset('css/login.css') }}" rel="stylesheet">
{% endblock %}


{% block content %}
    <div class="container">
        <div class="row">
            <div class="col-sm-6 col-md-4 col-md-offset-4">
                <h1 class="text-center login-title">Sign in to TravelExperience</h1>
                <div class="account-wall">
                    <img class="profile-img" src="{{ asset('img/photo.png') }}" alt="">
                    {% if error %}
                        <div>{{ error.messageKey|trans(error.messageData, 'security') }}</div>
                    {% endif %}
                    <form class="form-signin" action="{{ path('login_check') }}" method="post">
                        <input type="text" class="form-control" placeholder="Username" id="username" name="_username"
                               value="{{ last_username }}" required autofocus>
                        <input type="password" class="form-control" placeholder="Password" id="password"
                               name="_password"
                               required>
                        <button class="btn btn-lg btn-primary btn-block" type="submit">
                            Sign in
                        </button>
                        <label class="checkbox pull-left">
                            <input type="checkbox" id="remember_me" name="_remember_me" checked/>
                            Remember me
                        </label>
                        <a href="#" class="pull-right need-help">Need help? </a><span class="clearfix"></span>
                    </form>
                </div>
                <a href="{{ path('private_register') }}" class="text-center new-account">Create an account </a>
            </div>
        </div>
    </div>
{% endblock %}
```

### Form register User

1. Entity User with asserts, as below.
1. Creating twig form  
1. Formtype for users
1. Creating controller


#### Creating twig form

```twig
{% extends 'default/index.html.twig' %}

{% block title %}Sign Out{% endblock %}
 {% block css %}
     <link href="{{ asset('css/register.css') }}" rel="stylesheet">
 {% endblock %}
{% block id 'usuario' %}
    {% block content %}
        <div class="container marketing">
            <div class="row">
                {% if errors %}
                    <ul>
                        {% for error in errors %}
                            <li>{{ error.messageTemplate|trans(error.messageParameters, 'validators') }}</li>
                        {% endfor %}
                    </ul>
                {% endif %}
                <div class="col-lg-4">
                    {{ form_start(form) }}
                    {{ form_row(form.firstName) }}
                    {{ form_row(form.lastName) }}
                    {{ form_row(form.username) }}
                    {{ form_row(form.email) }}
                    {{ form_row(form.plainPassword.first) }}
                    {{ form_row(form.plainPassword.second) }}
                    <button type="submit">Register!</button>
                    {{ form_end(form) }}
                </div>
            </div>
        </div>
    {% endblock %}
```
#### Formtype for users

The forms are stored in the src/Forms
The formtype will be used in the controller, is better to define the formtype user outside the controller.

```php
class UserType extends AbstractType
{
    public function buildForm(FormBuilderInterface $builder, array $options)
    {
        $builder
            ->add('firstName',TextType::class,array( 'attr' => array('class' => 'span3')))
            ->add('lastName',TextType::class,array( 'attr' => array('class' => 'span3')))
            ->add('email', EmailType::class,array( 'attr' => array('class' => 'span3')))
            ->add('username', TextType::class,array( 'attr' => array('class' => 'span3')))
            ->add('plainPassword', RepeatedType::class, array(
                'type' => PasswordType::class,
                'first_options'  => array('label' => 'Password'),
                'second_options' => array('label' => 'Repeat Password'),
            ))
        ;
    }

    public function configureOptions(OptionsResolver $resolver)
    {
        $resolver->setDefaults(array(
            'data_class' => User::class,
        ));
    }
}
```

#### Creating controller

The routing in syfony 4 is better to put as annotation in the controller

```php
/**
     *
     * @Route("/{_locale}/register",name="private_register")
     *
     * @param Request $request
     * @param UserPasswordEncoderInterface $passwordEncoder
     * @return \Symfony\Component\HttpFoundation\RedirectResponse|Response
     */
    public function register(Request $request, UserPasswordEncoderInterface $passwordEncoder)
    {
        // 1) build the form
        $user = new User();
        $form = $this->createForm(UserType::class, $user,array('attr'=>array('class'=>'form-signin')));
        // 2) handle the submit (will only happen on POST)
        $form->handleRequest($request);
        if ($form->isSubmitted() && $form->isValid()) {
            // 3) Encode the password (you could also do this via Doctrine listener)
            $password = $passwordEncoder->encodePassword($user, $user->getPlainPassword());
            $user->setPassword($password);
            // 4) save the User!
            $em = $this->getDoctrine()->getManager();
            $em->persist($user);
            $em->flush();
            // ... do any other work - like sending them an email, etc
            // maybe set a "flash" success message for the user
            return $this->redirectToRoute('private');
        }
        return $this->render(
            'security/register.html.twig',
            array('form' => $form->createView(),'errors'=>$form->getErrors(true, false))
        );
    }
```
Now the system is ready to register users.

#### Remember me

Once a user is authenticated, you can allow users to choose to stay logged in for longer than the session lasts using a cookie with the remember_me option.
We add it to our firewall for Travel Users [https://symfony.com/doc/3.3/security/remember_me.html]:

```
 main:
   anonymous: ~
   provider: db_users
   form_login:
      login_path: private_login
      check_path: /login_check
      default_target_path: /private
   logout:
      path: /logout
      target: /
  remember_me:
      secret:   '%secret%'
      lifetime: 604800 # 1 week in seconds
      path:     /
```
And add the remmember me in the login form:

```
<label class="checkbox pull-left">
  <input type="checkbox" id="remember_me" name="_remember_me" checked />
   Remember me
</label>
```