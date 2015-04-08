For `has_one` association there is one catch. You (probably) have to define `force_non_association_create: true` because in other case every time the form is rendered the associated object will be destroyed (which is probably not what you expect).

```ruby
= link_to_add_association('add something', @form_obj, :comments,
    :force_non_association_create => true)
```

It's easy to overlook this info in the documentation. See also https://github.com/nathanvda/cocoon/pull/247 for more details.