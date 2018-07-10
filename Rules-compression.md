# Rules compressions

A rule without conditions is defined as `catch_all`.


### A catch_all rule, eliminates all previous rules and all subsequent rules of the same type

```ruby
can :read, Book, author_id: user.id
cannot :read, Book, private: true
can :read, Book
can :read, Book, id: 1
cannot :read, Book, private: true
```
becomes
```ruby
can :read, Book
cannot :read, Book, private: true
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

### If all rules are cannot rules, this is equivalent to no rules

```ruby
cannot :read, Book, private: true
```
becomes
```ruby
# nothing
```
