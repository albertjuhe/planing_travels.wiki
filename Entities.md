# Entities

Update entities after creation:

```
php bin/console doctrine:schema:update --force
```

## Entity Slugable

Travel entity will be sluggable, for this reason you need to install Gedmo doctrine extension and add in your entity the bundle:

```php
use Gedmo\Mapping\Annotation as Gedmo;
```

Create a slug field and define it as title sluggable.

```php
  /**
     * @Gedmo\Slug(fields={"title"})
     * @ORM\Column(length=128, unique=true)
     * @Expose
     */
    private $slug;
```
In the field slug, title will be stored in slug format.