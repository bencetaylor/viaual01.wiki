**ApplicationUser**

*felhasználót tárol*

adott alap mezők (e-mail ID)

* string FullName

**Group**

*csoportot tárol*

* string Name (ID)
* string Description
* string Owner (FK ApplicationUser ID)

**GroupApplication**

*csoportokba jelentkezéseket tárol*

* string GroupID (FK Group ID)
* string UserID (FK User ID)

**GroupMembership**

*csoporttagságokat tárol*

* string GroupID (FK Group ID)
* string UserID (FK User ID)

**GroupMemberFlag**

*csoporton belüli állapotot tárol*

* string GroupID (FK Group ID)
* string UserID (FK User ID)
* int Status (0 = waiting, 1 = can go, 2 = can't go)

