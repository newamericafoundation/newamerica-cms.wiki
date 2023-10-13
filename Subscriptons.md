Under the homepage, program pages, and The Thread, you can add a Subscribe Page. (It's optional for program pages, necessary for the homepage and The Thread.) The Subscribe Page must have slug `subscribe`. You can get to it both at its own url and from a modal on the parent page.

On a Subscribe Page, add subscription segments and be sure to override any incorrect list names, even if it's the only list (the list names are shown in the success message from the form). You can select which will be checked by default (but this checkbox won't have any effect if there's only one list, since then the checkboxes don't get shown, or on program lists on the org-wide subscribe).

After making changes the `clear_cache` management command needs to be run if you want changes to show immediately. Otherwise it will take a little while.

To update the subscriptions from Campaign Monitor, there's a button in the admin for superusers under "Commands" in the menu. This will add new lists but never deletes them, and it only compares list names to see if it already has one. If you're changing the name of a list in Campaign Monitor rather than adding a new list, it might be ideal just to edit the snippet directly (but if you do this, be very careful the you got the name exactly right, and test a signup afterwards).

When testing the form, be sure to use an email address shaped text string rather than just a keyboard smash, so Campaign Monitor doesn't reject it.