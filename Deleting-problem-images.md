Sometimes the image chooser breaks because someone has uploaded a problem image such as a large animated gif that causes the server to timeout when trying to resize it. Here's a terrible way to make things work again after happens.

1. When https://www.newamerica.org/admin/images/ won't load, generally there is a problem image on the first page, and the second page will work:  https://www.newamerica.org/admin/images/?p=2
2. If you very urgently need to make the images chooser work, first add 20 non-problem images here, to push the bad image(s) to the second page. https://www.newamerica.org/admin/images/multiple/add/
3. To find the id(s) of the problem image(s):
   1. If you haven't done step 2, go to the [second page of images](https://www.newamerica.org/admin/images/?p=2) and click on the first one. This image should have an id about 20 less than the most recent image, so add 20 to the id in the url (e.g. going from https://www.newamerica.org/admin/images/22062/ to https://www.newamerica.org/admin/images/22082/) and see if you get an error on that image. If yes, go on to step 4 to delete that image. If no, try the numbers decreasing from that that one (e.g., for 22082, try 22081, then 22080, etc.)
   1. If you have done step 2, go to the [first page of images](https://www.newamerica.org/admin/images/) and click on the first of the non-problem images you added. This image should have an id about 20 more than the previous most recent image, so subtract 20 from the id in the url (e.g. going from https://www.newamerica.org/admin/images/22102/ to https://www.newamerica.org/admin/images/22082/) and see if you get an error on that image. If yes, go on to step 4 to delete that image. If no, try the numbers decreasing from that that one (e.g., for 22082, try 22081, then 22080, etc.)
4. Once you've found a problem image, you can delete it in the shell. Here's an example of deleting it from the command line on your local machine, with the example id of 22082. Getting the image before deleting it helps with feeling more confident that it will be the right one.
   ```python
   heroku run --app newamericadotorg python manage.py shell
   >>> from wagtail.images import get_image_model
   >>> Image = get_image_model()
   >>> Image.objects.get(id=22082)
   <CustomImage: dog4.gif>
   >>> Image.objects.get(id=22082).delete()
   (1, {'home.CustomImage': 1})
   ```

So how do we best use a large animated gif? The best answer is to embed it, either as a video or from a service like giphy.