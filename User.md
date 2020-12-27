Oblast pro zprávu uživatelů

1. [login](https://github.com/tomkys144/ScoutProperty/wiki/User/_edit#login)
2. [logout](https://github.com/tomkys144/ScoutProperty/wiki/User/_edit#logout)
3. [getRoles](https://github.com/tomkys144/ScoutProperty/wiki/User/_edit#getRoles)
4. [switchRoles](https://github.com/tomkys144/ScoutProperty/wiki/User/_edit#switchRoles)

## login
```php
login(bool $response = false, array $data = [])
```
**response**
* false: žádám o přihlašovací odkaz
* true: posílám přihlašovací data od skautISu

**data**
* data od skautisu

## logout
```php
logout()
```

## getRoles
```php
getRoles()
```

## switchRoles
```php
switchRoles(int $RoleID)
```
**RoleID**
* ID role, na kterou se chci změnit