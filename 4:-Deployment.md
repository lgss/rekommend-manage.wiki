## Command line deployment

* Add the destination s3 bucket name to an `.env` file or by specifying it as part your release pipeline.
```
VUE_APP_S3D_BUCKET = your_bucket_name
```
* Run `vue-cli-service s3-deploy` on the command line from the project folder to begin deployment.
