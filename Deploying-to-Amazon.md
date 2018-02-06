# Deploying to Amazon

This project uses [Travis CI](https://travis-ci.org/hsus/changeforanimals) to manage building the site and deploying to Amazon S3.

Any merges or pull requests into the Master or Live branches will trigger a build and deployment to Amazon S3. Commits to Master will be pushed to the [staging bucket](http://staging.changeforanimals.humanesociety.org.s3-website-us-east-1.amazonaws.com). Commits to Live will be pushed to the [production bucket](http://production.changeforanimals.humanesociety.org.s3-website-us-east-1.amazonaws.com/) site. 

If you want to stage your content and see the changes before they are seen by public users, you should merge into or Master or make the changes on the master branch.