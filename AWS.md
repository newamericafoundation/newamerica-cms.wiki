# S3/cloudfront
- [fonts, logos, js, css](https://s3.console.aws.amazon.com/s3/buckets/newamericadotorg-static/?region=us-east-1&tab=overview)
  - [cloudfront distribution](https://console.aws.amazon.com/cloudfront/home?region=us-east-1#distribution-settings:E2W6DPGUOSXBC3)
- [images](https://s3.console.aws.amazon.com/s3/buckets/newamericadotorg/?region=us-east-1&tab=overview)
  - [cloudfront distribution](https://console.aws.amazon.com/cloudfront/home?region=us-east-1#distribution-settings:E3IZZ8NUJMHTIF)

# Routing

- [www.newamerica.org](https://console.aws.amazon.com/route53/home?region=us-east-1#resource-record-sets:ZUXD6U7N3008X) points to herokudns
- heroku does not seem to support naked urls with https. so newamerica.org is redirected to www.newamerica.org using a [s3 redirect](https://s3.console.aws.amazon.com/s3/buckets/newamerica.org/?region=us-east-1&tab=properties) behind a [cloudfront distribution](https://console.aws.amazon.com/cloudfront/home?region=us-east-1#distribution-settings:E2DSLIYY1C2K76). [More about this technique](https://simonecarletti.com/blog/2016/08/redirect-domain-https-amazon-cloudfront/)

# SSL

- certs handled by heroku's [ACM](https://devcenter.heroku.com/articles/automated-certificate-management)
