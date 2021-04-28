## Properties

### username

The username of the user

**Example**
```python
print(session.get_user('you').username)
# you
```

### id

The ID of the user.

### joined_timestamp

The ISO string representing the date the user joined.

### scratchteam

A boolean representing whether the user is a member of the Scratch Team.

### profile

The [UserProfile](/CubeyTheCube/scratchclient/wiki/UserProfile) object for the user.

**Example**
```python
print(session.get_user('jeffalo').profile.bio)
# i have released my brand new game maker plake!!

```