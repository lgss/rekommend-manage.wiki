## Command line deployment

* Add the name of the destination s3 bucket to an `.env` file or by specifying it as part your release pipeline.
```
VUE_APP_S3D_BUCKET = your_bucket_name
```
* Run `vue-cli-service s3-deploy` to deploy to an s3 bucket.
