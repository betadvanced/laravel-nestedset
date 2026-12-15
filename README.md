# See https://github.com/aimeos/laravel-nestedset/ for details
We cloned this repo while investigating the possibility of using the nested set model for solving our partner tree issues.
The problem was that the `NestedSet.php` has:
```
const PARENT_ID = 'parent_id';
```
and that field needs to be nullable for the lib to work properly

On the other hand, we have the same field in our DB, and it's not nullable. For root nodes we instead have a software-based convenction where the value 0 means "no parent".

Since the current plan is to slowly migrate the pre-existing system (the reports mainly) from the old pTree calculating cronjobs (all versions) to the new system. We need to be able to have both of them to co-exist at the same time.
And this column definition difference kills it for us.

So instead, we cloned the repo, changed the column name it uses to "nested_set_model", which will allow it to work with the pre-existing `parent_id` just fine.
Once we get rid of the old pTree implementation entirely, we can drop this fork and switch to the `parent_id` column.

