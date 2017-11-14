Available permissions:

_Here codenames are listed. In django admin 'web.add_gamepiece' can be found as: 'web | game piece | Can add game piece'_
* **add** permissions: to simplify we use this to determine whether the user can view all pages connected to this model, edit existing object and create new ones.
  * web.add_gamepiece
  * web.add_inventoryitem
  * web.add_gamepack
* web.rent.manage_rents: can modify rent objects, give out games, etc.
* web.rent.view_stat: view rent statistics page