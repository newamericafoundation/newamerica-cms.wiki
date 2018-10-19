newamerica-cms is deployed on a heroku instance. Domain registration and routing is handled by AWS's Route53, static files (js, css, fonts) and images are stored in 2 separate s3 buckets behind a cloudfront distribution.

[Heroku configs](https://github.com/newamericafoundation/newamerica-cms/wiki/Heroku) | [AWS setup](https://github.com/newamericafoundation/newamerica-cms/wiki/AWS) | [Deployment steps](https://github.com/newamericafoundation/newamerica-cms/wiki/Deployment)

## Resources
- [For an overview on deploying a django app to heroku](https://simpleisbetterthancomplex.com/tutorial/2016/08/09/how-to-deploy-django-applications-on-heroku.html)
- [How django connects to s3 with Boto3](https://simpleisbetterthancomplex.com/tutorial/2017/08/01/how-to-setup-amazon-s3-in-a-django-project.html)
  - this happens at the --collectstatic step of the build process. django copies all compiled javascript and css files to the s3 bucket specified in Heroku's environment variables as  STATIC_BUCKET
  - When someone adds an image on production, boto3 similarly move the image(s) to the s3 bucket specified by MEDIA_BUCKET in the environment variables.
  - Make sure you have an up to date, rotated AWS keys and Secrets in the environment variables as well
