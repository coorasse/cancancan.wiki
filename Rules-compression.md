# Rules compressions

An exhaustive list of rules that can be applied to compress and reduce rules at runtime.

A rule without conditions is defined as `catch_all`.

### A catch_all can rule, eliminates all subsequent adjacent can rules

```ruby
can :read, Book
can :read, Book, user_id: user.id
can :read, Book, public: true
```
becomes
```ruby
can :read, Book
```

### A catch_all cannot rule, eliminates all previous adjacent cannot rules

```ruby
cannot :read, Book, user_id: user.id
cannot :read, Book
```
becomes
```ruby
cannot :read, Book
```

### A catch_all can rule, eliminates all previous adjacent cannot rules

```ruby
cannot :read, Book, user_id: user.id
can :read, Book
```
becomes
```ruby
can :read, Book
```

### If a catch_all cannot rule is first, it can be removed

```ruby
cannot :read, Book
can :read, Book, author_id: user.id
```
becomes
```ruby
can :read, Book, author_id: user.id
```

### If a catch_all can rule is last, all previous rules can be removed

```ruby
can :read, Book, author_id: user.id
cannot :read, Book, private: true
can :read, Book
```
becomes
```ruby
can :read, Book
```

### If all rules are cannot rules, this is equivalent to no rules

```ruby
cannot :read, Book, private: true
```
becomes
```ruby
# nothing
```
