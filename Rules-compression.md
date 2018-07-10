# Rules compressions

An exhaustive list of rules that can be applied to compress and reduce rules at runtime.

A rule without conditions is defined as `catch_all`.

* A catch_all can rule, eliminates all subsequent can rules

```ruby
can :read, Book
can :read, Book, user_id: user.id
can :read, Book, public: true
```
becomes
```ruby
can :read, Book
```

* A catch_all cannot rule, eliminates all previous cannot rules

```ruby
cannot :read, Book, user_id: user.id
cannot :read, Book
```
becomes
```ruby
cannot :read, Book
```
