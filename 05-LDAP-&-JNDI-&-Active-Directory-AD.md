### Java example with embedded test directory server ApacheDS
```
Basically what we have here is that we have directory server which is some kind of database of users etc.
And then we have LDAP that is above this DS. So finally we can simplify talking about these aspects in one word -> we have LDAP server.
https://www.baeldung.com/java-ldap-auth
```

### What is LDAP and AD difference
```
About LDAP
LDAP is a protocol. Active Directory is a directory server. LDAP is a cross-platform open standard, but Active Directory is Microsoft's proprietary software meant for Windows users and applications. The primary use of LDAP is to query and modify directory servers.

Why use LDAP with Active Directory?
LDAP provides a means to manage user and group membership stored in Active Directory. LDAP is a protocol to authenticate and authorize granular access to IT resources, while Active Directory is a database of user and group information.

```