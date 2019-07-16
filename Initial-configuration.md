### Control Panel access

Route: ```/management```

**Automatically generated credentials:**

* Name: Admin
* Email: admin@energotour.com
* Password: secret

**Notes:**

By default (from initial "Laravel 5.2.28" commit), registration has been disabled, and the initial home controller has been replaced by the management controller.

Cascade deleting is enabled by default, be careful. e.g. While deleting either category or type - all places, and everything else connected to this entity will be deleted as well. Deleting place will also delete galleries. Deleting gallery will also delete images connected to this gallery. And vice versa - deleting images, gallery won't be deleted.